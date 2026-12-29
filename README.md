# R-Star 公开留证

本仓库用于核对[美国中性利率季度追踪](https://rstar.menzexuan.com/usa/tracking/)在官方发布前封存的快照。原始输入、研究程序、服务器日志和凭据不在公开范围内。

- `usa/YYYYQn/snapshot.sha256` 记录正式季度快照的 SHA-256。一个季度只追加一次。核验结果另行更新，首次快照保持原样。
- `checks/` 只存连通性检查材料，不含真实估计，不计入事前成绩。
- 在网站季度详情下载同一版的 `snapshot.json` 和本仓库对应摘要，在同一目录运行 `sha256sum -c snapshot.sha256`。保留文件原始字节，不要重新格式化。

独立时间证据来自 [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161.html) 签名回执。网站的 `evidence.json` 分开列出已取得的回执与公开提交。Git 提交日期可以自行设置，不能单独证明事前存在。时间戳签发时刻也不能证明网站首次公开的精确时刻。

## 非研究连通性检查

下载 `checks/2026-12-29/probe.json` 和同目录下的 `sample.sha256`。在含 OpenSSL、Python 3 和系统信任根的 Ubuntu 环境中运行以下命令。只在空的临时目录中解码文件。

```sh
python3 - <<'PY'
import base64, json, pathlib
p = json.loads(pathlib.Path("probe.json").read_text())
pathlib.Path("sample.txt").write_bytes(p["sample"].encode("utf8"))
for name, field in [("request.tsq", "request"), ("reply.tsr", "reply")]:
    pathlib.Path(name).write_bytes(base64.b64decode(p["tsa"][field], validate=True))
PY
sha256sum -c sample.sha256
CA=/etc/ssl/certs/DigiCert_Trusted_Root_G4.pem
openssl ts -verify -queryfile request.tsq -in reply.tsr -CAfile "$CA"
openssl ts -verify -data sample.txt -in reply.tsr -CAfile "$CA"
openssl ts -reply -in reply.tsr -text
```
