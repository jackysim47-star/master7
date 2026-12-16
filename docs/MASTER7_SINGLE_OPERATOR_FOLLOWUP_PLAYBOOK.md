# MASTER7 单人收尾 Playbook（完整版）

本清单用于“一个人完成收尾”的执行顺序。目标是先清除数据与资金风险，再开启用户可见功能。  
它不替代生产验收，也不授权直接上线支付或修改历史数据。

## 0. 收尾顺序（必须按依赖执行）

1. Render 旧资源数据保全回执（硬前置）
2. GSPAY+ MYR 上线就绪
3. 回调“已接收/未处理”闭环清理
4. `promos` 开放评估与放行

## 1) Render 数据保全（硬前置）

依据：`docs/MASTER7_P0_Render_Data_Preservation_Request_20261103.md`

完成定义（全部满足才算完成）：

- 已向 Render Support 提交工单并拿到工单编号
- 官方书面回复包含：
  - 旧 PostgreSQL 资源当前状态（存在/删除/迁移）
  - 实际保留期限或已删除确认
  - 是否仍可无损恢复、是否有快照/备份、恢复条件与费用
- 回执已脱敏保存（不含 URL、密码、token、会员明细）

## 2) GSPAY+ MYR 上线就绪（不扩功能）

依据：`docs/GSPAY.md`、`app/portal.tsx`（目前为“接线中”）

上线门槛（全部满足）：

- 回调凭据、签名、金额、会员、订单匹配规则通过
- 结算路径保持幂等（同一订单最多一次入账）
- 异常路径进入 review，不静默改账
- 运行时开关与运维回滚方案明确
- 仅在通过验收后，再从前端“接线中”切到可用

建议最小验证集：

```sh
npm run test:payments
npm run test:wallet
npm run test:wallet:http
```

## 3) 回调“已接收/未处理”清理

依据：`standalone/server.mjs`（管理页显示“已接收 / 未处理”）

收尾标准：

- 待处理回调队列降到可解释范围（0 或有明确工单/复核单）
- 每条事件有最终处理状态（processed/review_required/rejected）
- 无重复入账；账本与订单状态一致

建议验证集：

```sh
npm run test:payments
npm run test:finance-reconciliation
```

## 4) promos 放行（最后做）

依据：`app/portal.tsx`（当前“优惠与 VIP 正在准备”）

仅在前 3 项完成后执行：

- 规则、资格、奖励与风控验收完成
- 文案与状态从“准备中”切换到正式可用
- 放行后可被统一审计追踪

## 交付时必须同时给出的 4 份结果

1. Render 工单编号 + 官方结论摘要  
2. GSPAY+ MYR 验收通过证据（测试结果 + 开关状态）  
3. 回调积压清理结果（数量、处理状态、复核项）  
4. promos 放行结论（是否放行、为何放行）
