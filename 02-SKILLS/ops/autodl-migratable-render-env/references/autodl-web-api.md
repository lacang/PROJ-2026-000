# AutoDL 网页 API 速查

网页前端用 localStorage `token` 调后端，登录态在即可复用，不必修好前端表格。实例表格空白时这是主路径，不是应急。

## 鉴权
- 页面上下文 `fetch(path, {headers:{Authorization: localStorage.getItem('token')}})`。
- header 直接放 token 原值，**无** `Bearer ` 前缀。
- 缺 header → `{"code":"AuthorizeFailed","msg":"登录超时，请重新登录"}`。
- JWT exp 通常数月，一般不用担心过期。

## 实例接口
| 操作 | 方法 | 路径 | body |
|---|---|---|---|
| 列实例 | GET | /api/v1/instance | 无 |
| 无卡开机 | POST | /api/v1/instance/power_on | `{instance_uuid, payload:'non_gpu'}` |
| 有卡开机 | POST | /api/v1/instance/power_on | `{instance_uuid}` |
| 关机 | POST | /api/v1/instance/power_off | `{instance_uuid}` |
| 存镜像 | POST | /api/v1/instance/image/save | `{instance_uuid, image_name}` |

- `data.list[]` 关键字段：`uuid / status(shutdown|shutting_down|running) / start_mode(non_gpu) / gpu_idle_num / root_fs_used_size / root_fs_total_size / data_disk_used_size`。
- 关机异步：power_off 返回 Success 后 status 先变 `shutting_down`，轮询到 `shutdown` 才能存镜像。
- 字段名写错 → `RequestParameterIsWrong`（`name`≠`image_name`）；路径写错 → 纯文本 `404 page not found`。

## 镜像接口
- 存：`POST /api/v1/instance/image/save`，`{instance_uuid, image_name}`。官方要求关机状态存，镜像只拍系统盘、不拍数据盘。
- 读状态：`goto https://www.autodl.com/console/image` 读页面文本，按镜像名后几行匹配状态词（就绪/保存中/创建中）。约 20G 镜像打包要几分钟。
- `POST /api/v1/image/private/list` 空 `{}` 返回 RequestParameterIsWrong，别用它读状态。
- 状态词是"就绪"——监控脚本只认"正常/成功/保存成功/可用"会一直白等。

## 网盘接口
- `GET /api/v1/file_storage/list` → `data[]` 各区域 `{sign, name, status, free_size, max_size, default_size}`。
- `POST /api/v1/file_storage/init` body `{sign:'west-B'}` → `status:'creating'`。
- `/api/v1/file_storage/usage`、`/api/v1/file_storage/detail` 是 404，别用。
- 免费额度约 21G/区；网盘按区域隔离，换区后访问不到，跨区换卡别依赖它。

## 逆向新接口（bundle 文档不全时）
1. 主 bundle `https://www.autodl.com/assets/e44b32a0.js`（hash 会变，从页面 `script[src]` 读当前的）。
2. 正则 `re.findall(r'[a-f0-9]{8}\.js', bundle)` 列出所有 chunk。
3. 并行 `urllib.request.urlopen(base+chunk)` 下载，regex 搜 `/api/v1/[a-zA-Z0-9_/${}.-]+`。
4. 接口表集中在 `qt` 和 `$t` 对象：`qt={'start':'api/v1/instance/power_on','stop':_0xNNN(0xNNN,'key'),...}`——字面量直接可读，混淆项用 `_0xNNN(...)` 包着。
5. 找 body 字段：搜 `saveImage(` 等方法名的调用点，参数对象通常直接透传；不确定就一次发一个变体，看 RequestParameterIsWrong 反推正确字段名。
