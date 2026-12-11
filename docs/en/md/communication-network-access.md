# 3.6 Network & Firewall Requirements

When deploying Flocks in a restricted network, allow only the access your deployment needs. Use the table below to configure your firewall or security group. Where the table lists specific IPs, it shows all currently resolved IPs for ThreatBook domains and a subset for other public domains.

#### Local or Internal Network Access to Flocks

- Client access to Flocks WebUI and same-origin API: 5173/tcp
- The API path is under `/api` on the unified service entry point. There is no need to additionally open 8000/tcp.
- If a reverse proxy is placed in front, allow 80/443 according to the actual proxy address.

<style>
.vp-doc table.network-access-table {
  display: table;
  width: 100%;
  min-width: 920px;
  table-layout: fixed;
  border-collapse: collapse;
  background: #ffffff;
  border: 1px solid #d8dee4;
  font-size: 14px;
}
.vp-doc table.network-access-table col.ip {
  width: 24%;
}
.vp-doc table.network-access-table col.protocol {
  width: 7%;
}
.vp-doc table.network-access-table col.port {
  width: 9%;
}
.vp-doc table.network-access-table col.description {
  width: 30%;
}
.vp-doc table.network-access-table col.domain {
  width: 30%;
}
.vp-doc table.network-access-table th,
.vp-doc table.network-access-table td {
  padding: 10px 12px;
  border: 1px solid #e5e7eb;
  color: #374151;
  line-height: 1.55;
  vertical-align: top;
  background: #ffffff;
  word-break: break-word;
}
.vp-doc table.network-access-table th {
  background: #f6f8fa;
  color: #111827;
  font-weight: 700;
  text-align: left;
}
.vp-doc table.network-access-table th[colspan="5"] {
  padding: 13px 12px;
  background: #e5e7eb;
  color: #111827;
  border-top: 2px solid #9ca3af;
  border-bottom: 1px solid #c5cbd3;
  font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  font-size: 17px;
  font-weight: 900;
  letter-spacing: 0;
  text-align: center;
}
.vp-doc table.network-access-table td:nth-child(2),
.vp-doc table.network-access-table td:nth-child(3),
.vp-doc table.network-access-table tr:not(:first-child) th:nth-child(2),
.vp-doc table.network-access-table tr:not(:first-child) th:nth-child(3) {
  text-align: center;
}
.vp-doc table.network-access-table td:nth-child(2),
.vp-doc table.network-access-table tr:not(:first-child) th:nth-child(2) {
  white-space: nowrap;
}
.vp-doc table.network-access-table code {
  color: #1f2937;
  background: #f6f8fa;
  border: 1px solid #e5e7eb;
  border-radius: 4px;
  padding: 1px 4px;
  white-space: normal;
  overflow-wrap: anywhere;
  word-break: break-word;
}
.vp-doc table.network-access-table td:nth-child(5) code {
  word-break: break-all;
}
</style>

<table class="network-access-table">
  <colgroup>
    <col class="ip">
    <col class="protocol">
    <col class="port">
    <col class="description">
    <col class="domain">
  </colgroup>
  <tbody>
    <tr><th colspan="5"><strong>Online Installation: Mainland China Path (using the install_zh script)</strong></th></tr>
    <tr><th>Target IP</th><th>Protocol</th><th>Port</th><th>Access Description</th><th>Domain</th></tr>
    <tr><td><code>180.76.198.77</code><br><code>180.76.198.225</code><br><code>180.76.199.13</code></td><td>tcp</td><td>443</td><td>Source code and installation script download</td><td><code>gitee.com</code></td></tr>
    <tr><td><code>155.102.209.201</code><br><code>155.102.209.202</code><br><code>155.102.209.203</code></td><td>tcp</td><td>443</td><td>Python package download</td><td><code>mirrors.aliyun.com</code></td></tr>
    <tr><td><code>155.102.209.201</code><br><code>155.102.209.202</code><br><code>155.102.209.203</code></td><td>tcp</td><td>443</td><td>npm package download</td><td><code>registry.npmmirror.com</code></td></tr>
    <tr><td><code>155.102.209.201</code><br><code>155.102.209.202</code><br><code>155.102.209.203</code></td><td>tcp</td><td>443</td><td>Browser dependency download</td><td><code>cdn.npmmirror.com</code></td></tr>
    <tr><td><code>62.146.173.132</code></td><td>tcp</td><td>443</td><td>uv installation script download</td><td><code>astral.org.cn</code></td></tr>
    <tr><td><code>104.21.25.131</code><br><code>172.67.134.65</code></td><td>tcp</td><td>443</td><td>uv backup source</td><td><code>uv.agentsmirror.com</code></td></tr>
    <tr><td><code>104.26.12.77</code><br><code>104.26.13.77</code><br><code>172.67.68.3</code></td><td>tcp</td><td>443</td><td>uv official fallback source</td><td><code>astral.sh</code></td></tr>
    <tr><th colspan="5"><strong>Online Installation: International Path (using the install script)</strong></th></tr>
    <tr><th>Target IP</th><th>Protocol</th><th>Port</th><th>Access Description</th><th>Domain</th></tr>
    <tr><td><code>20.27.177.113</code></td><td>tcp</td><td>443</td><td>Source repository, archives, and Release download</td><td><code>github.com</code></td></tr>
    <tr><td><code>185.199.108.133</code><br><code>185.199.109.133</code><br><code>185.199.110.133</code></td><td>tcp</td><td>443</td><td>One-click installation script and nvm installation script download</td><td><code>raw.githubusercontent.com</code></td></tr>
    <tr><td><code>151.101.0.223</code><br><code>151.101.64.223</code><br><code>151.101.128.223</code></td><td>tcp</td><td>443</td><td>Python package download</td><td><code>pypi.org</code></td></tr>
    <tr><td><code>104.16.0.34</code><br><code>104.16.1.34</code><br><code>104.16.2.34</code></td><td>tcp</td><td>443</td><td>npm package download</td><td><code>registry.npmjs.org</code></td></tr>
    <tr><td><code>104.26.12.77</code><br><code>104.26.13.77</code><br><code>172.67.68.3</code></td><td>tcp</td><td>443</td><td>uv installation script download</td><td><code>astral.sh</code></td></tr>
    <tr><td><code>104.16.212.131</code><br><code>104.16.213.131</code></td><td>tcp</td><td>443</td><td>Node.js package download</td><td><code>nodejs.org</code></td></tr>
    <tr><th colspan="5"><strong>ThreatBook Capabilities</strong></th></tr>
    <tr><th>Target IP</th><th>Protocol</th><th>Port</th><th>Access Description</th><th>Domain</th></tr>
    <tr><td><code>106.75.20.76</code></td><td>tcp</td><td>443</td><td>Call ThreatBook model service</td><td><code>llm.threatbook.cn</code></td></tr>
    <tr><td><code>165.154.193.42</code></td><td>tcp</td><td>443</td><td>Call ThreatBook model service</td><td><code>llm.threatbook.io</code></td></tr>
    <tr><td><code>106.75.9.53</code><br><code>106.75.12.3</code><br><code>117.50.12.40</code><br><code>117.50.19.28</code></td><td>tcp</td><td>443</td><td>X community, onboarding page, or service access</td><td><code>x.threatbook.com</code></td></tr>
    <tr><td><code>199.60.103.26</code><br><code>199.60.103.126</code></td><td>tcp</td><td>443</td><td>Onboarding page or service access</td><td><code>threatbook.io</code></td></tr>
    <tr><td><code>106.75.36.224</code><br><code>106.75.36.226</code><br><code>123.59.51.113</code><br><code>123.59.72.253</code></td><td>tcp</td><td>443</td><td>MCP service access</td><td><code>mcp.threatbook.cn</code></td></tr>
    <tr><td><code>106.75.93.64</code></td><td>tcp</td><td>443</td><td>Check intelligence updates</td><td><code>static.threatbook.cn</code></td></tr>
    <tr><td><code>106.75.86.162</code><br><code>106.75.109.189</code></td><td>tcp</td><td>443</td><td>Download intelligence updates</td><td><code>static-js.threatbook.cn</code></td></tr>
    <tr><td><code>106.75.109.119</code></td><td>tcp</td><td>443</td><td>Cloud static resources</td><td><code>static-css.threatbook.cn</code></td></tr>
    <tr><td><code>117.50.2.211</code></td><td>tcp</td><td>443</td><td>Platform update resources</td><td><code>static-img.threatbook.cn</code></td></tr>
    <tr><td><code>106.75.36.224</code><br><code>106.75.36.226</code><br><code>123.59.51.113</code><br><code>123.59.72.253</code></td><td>tcp</td><td>443</td><td>Threat intelligence cloud API</td><td><code>api.threatbook.cn</code></td></tr>
    <tr><td><code>106.75.21.133</code><br><code>106.75.62.233</code><br><code>106.75.85.91</code><br><code>106.75.87.106</code></td><td>tcp</td><td>443</td><td>Cloud sandbox</td><td><code>s.threatbook.com</code></td></tr>
    <tr><th colspan="5"><strong>Flocks Pro Cloud Account</strong></th></tr>
    <tr><th>Target IP</th><th>Protocol</th><th>Port</th><th>Access Description</th><th>Domain</th></tr>
    <tr><td><code>106.75.36.224</code><br><code>106.75.36.226</code><br><code>123.59.51.113</code><br><code>123.59.72.253</code></td><td>tcp</td><td>443</td><td>Cloud account login page</td><td><code>passport.threatbook.cn</code></td></tr>
    <tr><td><code>106.75.19.23</code></td><td>tcp</td><td>443</td><td>Console API, login exchange, heartbeat, and node sync</td><td><code>portalflocks.threatbook.cn</code></td></tr>
    <tr><th colspan="5"><strong>Flocks Pro Downloads</strong></th></tr>
    <tr><th>Target IP</th><th>Protocol</th><th>Port</th><th>Access Description</th><th>Domain</th></tr>
    <tr><td>Varies (may come from the CDN provider's IP pool)</td><td>tcp</td><td>443</td><td>Installer download CDN</td><td><code>flockspro-res.threatbook.cn</code></td></tr>
    <tr><th colspan="5"><strong>Flocks Hub Online Download</strong></th></tr>
    <tr><th>Target IP</th><th>Protocol</th><th>Port</th><th>Access Description</th><th>Domain</th></tr>
    <tr><td><code>106.75.19.23</code></td><td>tcp</td><td>443</td><td>Cloud plugin catalog, plugin package download, or enterprise delivery Hub download service</td><td><code>portalflocks.threatbook.cn</code></td></tr>
    <tr><td><code>20.27.177.113</code></td><td>tcp</td><td>443</td><td>GitHub repository and source download</td><td><code>github.com</code></td></tr>
    <tr><td><code>20.27.177.116</code></td><td>tcp</td><td>443</td><td>GitHub catalog API</td><td><code>api.github.com</code></td></tr>
    <tr><td><code>20.27.177.114</code></td><td>tcp</td><td>443</td><td>GitHub source archive download</td><td><code>codeload.github.com</code></td></tr>
    <tr><td><code>185.199.108.133</code><br><code>185.199.109.133</code><br><code>185.199.110.133</code></td><td>tcp</td><td>443</td><td>GitHub raw file download</td><td><code>raw.githubusercontent.com</code></td></tr>
    <tr><td><code>185.199.108.133</code><br><code>185.199.109.133</code><br><code>185.199.110.133</code></td><td>tcp</td><td>443</td><td>GitHub large file resource download</td><td><code>objects.githubusercontent.com</code></td></tr>
    <tr><td><code>185.199.108.154</code><br><code>185.199.109.154</code><br><code>185.199.110.154</code></td><td>tcp</td><td>443</td><td>GitHub Release asset download</td><td><code>github-releases.githubusercontent.com</code></td></tr>
    <tr><td><code>216.150.1.1</code></td><td>tcp</td><td>443</td><td>clawhub Skill search</td><td><code>clawhub.com</code></td></tr>
    <tr><td><code>104.18.10.59</code><br><code>104.18.11.59</code></td><td>tcp</td><td>443</td><td>clawhub Skill package download</td><td><code>wry-manatee-359.convex.site</code></td></tr>
    <tr><td><code>64.239.109.129</code><br><code>64.239.123.1</code></td><td>tcp</td><td>443</td><td>skills.sh Skill search or resolution</td><td><code>skills.sh</code></td></tr>
    <tr><td><code>64.239.109.65</code><br><code>64.239.123.129</code></td><td>tcp</td><td>443</td><td>skills.sh Skill search or resolution</td><td><code>www.skills.sh</code></td></tr>
    <tr><td><code>106.75.6.154</code></td><td>tcp</td><td>443</td><td>SafeSkill CLI search or download</td><td><code>safeskill.cn</code></td></tr>
    <tr><th colspan="5"><strong>IM Channels</strong></th></tr>
    <tr><th>Target IP</th><th>Protocol</th><th>Port</th><th>Access Description</th><th>Domain</th></tr>
    <tr><td><code>139.177.246.206</code><br><code>139.177.246.207</code></td><td>tcp</td><td>443</td><td>Feishu bot or open-platform API</td><td><code>open.feishu.cn</code></td></tr>
    <tr><td><code>173.222.248.68</code><br><code>173.222.248.72</code></td><td>tcp</td><td>443</td><td>Lark international bot or open-platform API</td><td><code>open.larksuite.com</code></td></tr>
    <tr><td><code>161.117.70.119</code></td><td>tcp</td><td>443</td><td>DingTalk bot or open-platform API</td><td><code>api.dingtalk.com</code></td></tr>
    <tr><td><code>43.163.165.94</code></td><td>tcp</td><td>443</td><td>WeCom bot WebSocket / callback capability</td><td><code>openws.work.weixin.qq.com</code></td></tr>
    <tr><td>Resolve according to the MCP Host returned by WeCom</td><td>tcp</td><td>443</td><td>MCP URL returned by the WeCom <code>wecom_mcp</code> runtime</td><td>Resolve according to the MCP Host returned by WeCom</td></tr>
    <tr><td><code>43.163.165.187</code><br><code>43.163.179.90</code></td><td>tcp</td><td>443</td><td>WeChat channel</td><td><code>ilinkai.weixin.qq.com</code></td></tr>
    <tr><td><code>114.221.149.151</code><br><code>114.222.112.72</code><br><code>121.229.91.162</code></td><td>tcp</td><td>443</td><td>WeChat channel CDN</td><td><code>novac2c.cdn.weixin.qq.com</code></td></tr>
    <tr><td>Resolve according to Slack service</td><td>tcp</td><td>443</td><td>Slack API and Socket Mode WebSocket</td><td><code>slack.com</code><br><code>api.slack.com</code><br><code>wss.slack.com</code></td></tr>
    <tr><td><code>149.154.166.110</code></td><td>tcp</td><td>443</td><td>Telegram Bot API</td><td><code>api.telegram.org</code></td></tr>
    <tr><td>Resolve according to customer mail service</td><td>tcp</td><td><code>993</code><br><code>587</code><br><code>465</code></td><td>Email integration IMAP receiving and SMTP sending</td><td>Customer email provider or enterprise email IMAP / SMTP domain</td></tr>
  </tbody>
</table>

*Resolved IPs can change with DNS routing. Prefer a domain allowlist if your egress policy supports it. If you can only allowlist IP addresses, confirm the IP ranges for the download domain with the CDN provider and use on-site DNS results for the other domains.*

#### Minimum Required Runtime Egress

- Allow the Flocks unified service port plus the model service Host.
- Open other network domains only as required by actual usage.
