# mender-deployments-liubiao

自维护的 Mender `deployments` 服务（部署与 OTA 下发），基于上游 [mendersoftware/mender-server](https://github.com/mendersoftware/mender-server) v4.1.4。仿照 Mender 企业版提供四项部署功能：**计划部署**（定时开始）、**失败重试**（每台设备的尝试次数）、**分阶段发布**（按比例分批）、**限制最大设备数**，供自维护前端 [mender-gui-liubiao](https://git.skyrisai.com/yuzus/mender-gui-liubiao) 的部署向导、“已计划”页和部署报告使用。

## 仓库约定

| 项目 | 内容 |
|---|---|
| 基线 | tag `upstream-v4.1.4` = 上游 `v4.1.4`（`89f60e8f1d9f2923e66f45d3bc8d21deb5fed475`），取自快照 fork [Lenoud/mender-server](https://github.com/Lenoud/mender-server)，保留上游完整历史 |
| 改动方式 | 除 `liubiao/` 目录外，仓库内容与上游 tag 完全一致。**不直接修改上游源码**，修改写成 `liubiao/patches/*.patch`，构建时应用 |
| 代码托管 | GitLab [yuzus/mender-deployments-liubiao](https://git.skyrisai.com/yuzus/mender-deployments-liubiao)（私有，`main` 受保护，改动走 MR）为主；GitHub [Lenoud/mender-deployments-liubiao](https://github.com/Lenoud/mender-deployments-liubiao)（公开）为快照，GitLab 合入后推送同步 |
| 构建 | GitLab CI，配置在 `liubiao/.gitlab-ci.yml`（项目设置的 CI 配置路径；根目录 `.gitlab-ci.yml` 是上游的，不使用）：`liubiao/verify.sh` 核对基线与补丁 SHA256 → 临时 MongoDB 8.0.28 跑 deployments 全部存储测试 → `liubiao/Dockerfile` 应用补丁、跑公共包与本服务单测、构建镜像。MR 只构建，`main` 推送 Harbor |
| 镜像 | `harbor.skyrisai.com/develop/mender-deployments-liubiao:upstream-4.1.4-main-<commit前8位>-<时间>`，二进制版本号 `v4.1.4+liubiao.<commit前8位>` |
| 部署 | `k8s_services` 的 `mender/values-prod.yaml` 中 `deployments.image` |

`git diff upstream-v4.1.4` 只应看到 `liubiao/` 目录（以及 GitLab 初始化生成的 `.gitlab/merge_request_templates/`）；CI 用 `liubiao/verify.sh` 核对，基线写在 `liubiao/upstream.env`。

## 补丁

补丁按文件名顺序应用，SHA256 登记在 `liubiao/patches/SHA256SUMS`。

| 补丁 | 内容 |
|---|---|
| `0001-deployments-scheduled-deployments.patch` | 计划部署（定时开始），见下文 |
| `0002-deployments-retries.patch` | 失败重试（`retries` / `attempts`），见下文 |
| `0003-deployments-phased-rollout.patch` | 分阶段发布（多个 `phases`），放开 0001 的单阶段限制，见下文 |
| `0004-deployments-device-limit.patch` | 限制最大设备数（`max_devices`），见下文 |

企业版的这些功能都不是独立组件，而是闭源 `deployments` 镜像整体替换开源同名服务后提供的，逻辑都在“设备取更新”和“设备上报状态”两处，没有定时器。本仓库按同样逻辑打补丁，接口字段与企业版一致，前端企业版代码可直接复用；与官方行为不同或无法确认的地方见下文“与官方企业版的差异”。

### 计划部署（0001）

- **创建**：`POST /api/management/v1/deployments/deployments`（以及按分组创建）接受企业版格式的 `phases`，第一个阶段的 `start_ts` 是开始时间，最多在 `DEPLOYMENTS_SCHEDULE_MAX_AHEAD`（默认 `72h`，Go duration 格式）之后，否则返回 400。开始时间早于当前时间等同于立即开始。
- **下发**：设备取更新时，最早的未完成部署未到开始时间则返回“暂无更新”，不建设备部署记录，**也不跳过它去取更新的部署**。开源版按创建时间往后找部署，跳过的话设备装完新部署后就再也找不到这个计划部署。
- **列表**：`status=scheduled` 只列未到开始时间、未结束的部署；`status=pending` 排除它们。数据库中计划部署的状态仍是 `pending`，接口输出时显示为 `scheduled`。
- **取消**：沿用原有中止接口 `PUT .../deployments/{id}/status`（`aborted`）。

### 失败重试（0002）

- **创建**：创建接口（含按分组创建）接受 `retries`：每台设备失败后最多再试几次，`0`～`99`（总尝试次数最多 100，与前端输入框一致），超出返回 400。不填等于 `0`，行为与开源版相同。
- **记录**：设备部署创建时从部署复制 `retries`，并记 `attempts=1`（当前第几次尝试）。
- **失败时**：设备上报 `failure`，且 `attempts <= retries` 时，不记失败，而是把这条设备部署恢复成 `pending`、`attempts` 加 1，清掉上次的子状态和设备请求；统计从原状态转回 `pending`，`failure` 不增加，部署状态也不回退（保持“进行中”）。设备下一次轮询拿到**同一个部署**重新安装。次数用完后的那次失败才真正记为 `failure`。
- **防重复**：恢复后、设备重新取部署前收到的 `failure` 视为上一次尝试的重复上报（如网络重发），直接忽略；恢复操作按“状态 + attempts”原子更新，同一次失败只消耗一次重试。
- **输出**：部署输出 `retries`；设备列表（`GET .../deployments/{id}/devices/list`）每项输出 `attempts`、`retries`，前端显示为“尝试次数 attempts / retries+1”。上一次尝试的日志保留，第二次失败上传的日志会覆盖它。
- **不影响**：成功、`already-installed`、`noartifact`、中止都不触发重试；配置部署（deviceconfig）不支持重试。

### 分阶段发布（0003）

- **创建**：`phases` 可以有多个阶段，每段 `batch_size` 是百分比，`start_ts` 是开始时间。校验规则：
  1. 只有最后一个阶段可以不填 `batch_size`（表示剩余设备）；其余阶段 `1`～`99`，这些阶段之和小于 100，全部阶段之和不超过 100。
  2. 只有第一个阶段可以不填 `start_ts`（表示立即开始）；后续阶段必须填，且晚于上一个阶段。早于当前时间的开始时间等同于已经开始。
  3. 第一个阶段最多在 `DEPLOYMENTS_SCHEDULE_MAX_AHEAD` 之后开始；**最后一个阶段最多在第一个阶段开始（不填或已过去时按当前时间）后 `DEPLOYMENTS_SCHEDULE_MAX_AHEAD` 开始**。默认 72 小时时，整个发布最晚在创建后 144 小时进入最后一个阶段。
  4. 按目标设备数，每个阶段至少分到 1 台设备，否则返回 400（例如 5 台设备时 10% 的阶段分不到设备）。
- **设备数**：非最后阶段 `floor(设备总数 × batch_size / 100)`，与前端 `getPhaseDeviceCount` 一致；最后一个阶段取**剩余全部设备**，保证部署最终覆盖全部目标设备并能结束。多数情况与前端显示的“向上取整”相同；几个阶段的小数部分加起来超过 1 时（如 10 台设备 15%/15%/剩余），最后阶段会比前端显示多 1 台。
- **补全**：创建时为每个阶段生成 `id`，最后一个阶段的 `batch_size` 写成剩余比例，第一个阶段没有 `start_ts` 时写成创建时间。
- **下发**：已开始的各阶段设备数累加成当前允许数，设备轮询时先到先得：先在部署的 `device_count` 上原子地占一个名额（`device_count` 小于允许数才加 1），占到才创建设备部署；名额用完时返回“暂无更新”，**也不跳过它去取更新的部署**（理由同计划部署）。正在重试的设备沿用原来的设备部署，不占新名额。并发轮询不会超出名额。
- **输出**：部署的 `phases[]` 带 `id`、`batch_size`、`start_ts`、`device_count`；`device_count` 按已分到部署的设备数依次填满各阶段算出，不入库。
- **状态**：第一个阶段开始前是 `scheduled`；开始后按设备上报的状态为 `pending`（还没有设备开始）或 `inprogress`，阶段之间也保持 `inprogress`；全部目标设备都有结果后 `finished`。中止接口照常可用，未分到部署的设备不会再收到它。
- **不做**：`uniform_phases`、动态分组、暂停（`update_control_map`，客户端 mender-update 5.x 已不支持）。

### 限制最大设备数（0004）

- **创建**：创建接口（设备列表、全部设备、按分组）接受企业版同名字段 `max_devices`（非负整数，`0` 或不填表示不限制，负数返回 400）。请求值存在 `deploymentconstructor.max_devices`；生效上限 = `min(max_devices, 目标设备数)`，写入部署顶层的 `max_devices`（开源版原本就用它表示目标设备数、判断部署结束）。接口输出的 `max_devices` 是生效上限，`device_count` 是已领取的设备数。
- **下发**：先来检查更新的设备领取：在 `device_count` 上原子占名额（小于生效上限才加 1），占到才创建设备部署。**领满后其余设备跳过本部署、继续找更新的部署，不排队**（与开源版达到 `MaxDevices` 后的处理一致）。已是目标版本（`already-installed`）、没有匹配制品（`noartifact`）的设备也会领取并占名额。
- **结束**：生效上限数量的设备都有结果（成功、失败、已安装等）后部署结束；这些设备之外的目标设备不会再收到它。
- **与重试**：重试中的设备沿用原来的设备部署，不占新名额；用完次数记失败后也不腾出名额。
- **与分阶段**：各阶段名额按生效上限计算（非最后阶段 `floor(上限 × 比例 / 100)`，最后阶段取剩余），每段至少 1 台的校验也按生效上限。当前阶段满、总名额未满时，未领取的目标设备返回“暂无更新”并排队等下一阶段（任何一台都可能在下一阶段领到）；总名额领满后其余设备跳过、不再排队。
- **与计划部署**：第一阶段开始前所有目标设备都排队（同 0001）。

### 与官方企业版的差异

企业版 `deployments` 闭源，下面是对照官方文档（[部署概述](https://docs.mender.io/overview/deployment)）、官方 OpenAPI 规范（[openapi.yaml](https://docs.mender.io/api/openapi.yaml)）和[企业版更新日志](https://docs.mender.io/release-information/release-notes-changelog/mender-server-enterprise)得出的结论（2026-12-02 核对）。决定：保持现状，以下差异是有意为之或无法确认，不再向官方靠拢。

**与官方一致**：字段名与含义（`retries`、`phases[].id/batch_size/start_ts/device_count`、设备 `attempts`、`max_devices`）；分阶段没有已开始的阶段时不返回部署、也不跳过（官方选择算法的 Phase check）；比例向下取整、算出 0 台返回 400、最后阶段取剩余、第一阶段可不填开始时间；重试在服务端进行，同一次失败重复上报不增加 `attempts`（官方 deployments-enterprise 2.3.0 的修复）；`max_devices` 达到后部署结束，已领取数达到上限时跳过该部署（官方 4.0.0 MEN-7847 的修复）。

| 项目 | 官方 | 本仓库 | 性质 |
|---|---|---|---|
| `max_devices` 适用范围 | 只在动态部署（v2 接口，按 `filter_id` 的动态分组）有；v1 设备列表、全部设备、静态分组的创建接口没有该字段，官方界面也只在动态分组时可勾选 | 设备列表、全部设备、按分组的 v1 创建接口都接受 | 扩展（没有动态分组，按需求放开） |
| `max_devices` + 分阶段 | 阶段设备数按创建时分组里的设备总数计算，文档未提 `max_devices` 会缩小阶段名额（推断：10 台、上限 4、50%/剩余时第一阶段名额 5，4 台可能都在第一阶段领完） | 先把总数降到生效上限，再按比例分阶段（同例为 2/2） | 自定（官方对静态部署无定义） |
| 阶段计数 | 每个阶段单独记 `device_count`（在本阶段内请求过更新的设备数） | 只记部署总数，按已开始阶段名额累加放行；第一阶段没领满的名额顺延到后续阶段；接口的阶段 `device_count` 按顺序填满推算，设备在第二阶段才来时显示上可能算进第一阶段 | 实现不同；官方是否顺延无法确认 |
| 时间与次数限制 | 规范只限 `phases` 最多 100 个 | 第一阶段最多提前 `DEPLOYMENTS_SCHEDULE_MAX_AHEAD`（72h）；最后阶段最多在第一阶段开始后同一上限；`retries` 最大 99 | 自加保护（未开始的部署会挡住后续部署） |
| 官方较新的字段 | `batch_size_devices`（按台数分批）、`uniform_phases`（等间隔阶段）、阶段 `status`/`initial_batch_device_count`、部署 `current_phase`/`phase_count`/`initial_device_count` | 不支持（`batch_size_devices`、`uniform_phases` 不识别） | 未做；前端 4.1.4 不使用这些字段 |
| 重试期间的统计与状态 | 文档未写 | 不计入 `failure`，部署状态不回退 | 无法确认 |

### 已知影响

- 未开始的计划部署，以及分阶段发布中还没轮到的设备，都会让同一批设备上之后创建的部署排队，直到轮到它们并执行完。限制了最大设备数的分阶段部署，在总名额领满之前所有未领取的目标设备都会排队。前端在创建部署时会提醒未开始的计划部署并提供取消入口；紧急发布要先取消（中止）它们。上限越短，影响窗口越短。
- 重试会让失败设备在同一个部署上反复安装，失败原因不消除时会把 `retries+1` 次尝试都用完；每次尝试都会重新下载制品。
- 换回上游开源镜像时：多阶段部署会变成立即全量下发，重试不再生效（已在重试中的设备按 `pending` 继续拿到部署）。换回前先确认没有未开始的计划部署和未完成的分阶段部署。

## 本地验证补丁

```bash
sh liubiao/verify.sh
for p in liubiao/patches/*.patch; do git apply "$p"; done
(cd backend && go test -tags nopkcs11 -short ./services/deployments/...)
# 存储测试需要 MongoDB：TEST_MONGO_URL=mongodb://<地址>:27017 go test -tags nopkcs11 ./services/deployments/store/mongo/...
git checkout -- backend && git clean -n backend   # 确认后删除补丁新增的文件
```

## 升级上游

1. 先同步 fork `Lenoud/mender-server` 拿到新 tag，再把新 tag 合入本仓库 `main`（保留上游历史，`liubiao/` 不会冲突），新建 `upstream-<tag>` 基线 tag。
2. `git apply --check` 确认补丁仍能应用；不能应用时按新代码重写补丁并重新跑单测和存储测试，重点核对设备取部署的流程（`getNewDeploymentForDevice`）、设备状态上报（`updateDeviceDeploymentStatus`）和按状态查询。
3. 更新 `liubiao/upstream.env`、`liubiao/patches/SHA256SUMS`、Dockerfile 与 CI 中的 Go/Mongo 镜像版本，走 MR 合入后由 CI 构建新镜像。
