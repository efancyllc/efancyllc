# EFANCY LLC

We test web forms and build calculators for small teams. Try these examples with fictional data.

- **[Find a lost form receipt](https://efancyllc.github.io/form-receipt-lab/)**. The repair desk saved your request, but you saw no confirmation. Compare looking up the receipt with submitting again. Download the event log to see which choice creates a second job. [Playwright tests](https://github.com/efancyllc/form-receipt-lab/blob/main/tests/browser.mjs)
- **[Plan two visits](https://efancyllc.github.io/last-bonus-day/)**. Both visits fall on Thursdays. Skip the later highlighted date and both visits move a week earlier. Use the next month arrow if needed. [Source and offline copy](https://github.com/efancyllc/last-bonus-day)
- **[Read a one-page payout review (PDF)](https://invoice-row-check.reassuringpineapple64.chatgpt.site/processor-review-example.pdf)**. The payout and the bank deposit both say `OUT-22`. The payout is USD 325 and the deposit is USD 320. The review flags the USD 5 difference for follow-up. [Try the reconciliation tool](https://invoice-row-check.reassuringpineapple64.chatgpt.site/stripe-paypal-reconciliation)

[表单测试](https://efancyllc.github.io/form-receipt-lab/)演示提交后没看到回执，再点一次会发生什么。[双语用券日历](https://efancyllc.github.io/last-bonus-day/)能倒推最晚使用日期。[英文对账样本](https://invoice-row-check.reassuringpineapple64.chatgpt.site/processor-review-example.pdf)展示如何查出编号相同、金额相差 5 美元的两条记录。

## Can two exports match to the cent and still be wrong?

Both copies of invoice `M-105` have four lines, the same set of SKUs and a total of $210.50. One extra line of film offsets a missing line of bags.

| Item | Per line (USD) | Expected lines | Extracted lines |
| --- | ---: | ---: | ---: |
| Bags · `BK-210` | 60.00 | 2 | 1 |
| Film · `FL-003` | 60.00 | 1 | 2 |
| `007` | 30.50 | 1 | 1 |

[Run the SQLite query](https://gist.github.com/efancyllc/a67b66ac8de864daedb10e149ef85bb6). It counts copies of each invoice, SKU, quantity and unit price combination. On `M-106`, both exports contain the same repeated line, so the query flags nothing.

## Four more checks

| Question | Try it |
| --- | --- |
| A 12-pack at USD 24 becomes a 10-pack at USD 22. Which costs less for 60 pieces? | [n8n](https://gist.github.com/efancyllc/9e8011c08e779ebd62ae5057c8c76cfe) · Five old cases cost USD 120. Six new cases cost USD 132. |
| What can a staff member still see after losing access to a shop? | [PostgreSQL with PGlite](https://gist.github.com/efancyllc/d985b9b27b817c091b0bf2b2f771a782) · Test receipt IDs and totals by currency after each membership change in one local session. |
| If 3 of 18 files contain errors, how often will 5 random checks miss all 3? | [Python](https://gist.github.com/efancyllc/7c95306197f3a01b261d67b13091fb5b) · About 35% of the time when you sample without replacement. Try grouping the files by source. |
| How many sales cover a USD 149 listing fee at USD 40 contribution per sale? | [TypeScript](https://gist.github.com/efancyllc/d0968411312bf9c2b812d695b7d93a8d) · Four. Compare what happens when the sales count is blank, zero or four. |

## Work with us · 项目咨询

**One-form QA pilot · USD 125 proposed.** On an agreed test page, we check a normal submission, a double tap and a simulated lost response. You get a short recording, steps to reproduce each issue and a prioritized fix list. [See a sample finding or request a reply](https://clean-visit-math.reassuringpineapple64.chatgpt.site/request?for=receipt&via=github). You can also [email us](mailto:info@efancyllc.com?subject=Form%20QA%20pilot). Use fictional data only. Please leave out passwords and test links.

Reviewing payouts? [See the proposed USD 29 scope and sample](https://invoice-row-check.reassuringpineapple64.chatgpt.site/request?for=clearing&via=github). One provider, one USD period, up to 20 redacted payouts and 20 bank credits. Confirm price and timing before any work.

For a quote, email **[info@efancyllc.com](mailto:info@efancyllc.com)** with a fictional example, the result you expect and how often you run the task. Plain text is enough. Please omit client data, credentials, screenshots and payment details.

单个表单测试预估 125 美元，覆盖正常提交、重复点击和模拟回执丢失，交付录屏、复现步骤和修复建议。[查看示例或申请回信](https://clean-visit-math.reassuringpineapple64.chatgpt.site/request?for=receipt&via=github)，也可以直接用中文邮件咨询。请勿附上真实客户资料或登录信息。

我们也可以帮你核对发票明细、比较供应商报价，或检查不同门店的报表权限。比如，同一款商品原来每箱 12 件、24 美元，现在每箱 10 件、22 美元。买 60 件，实际要多付 12 美元。想把这类核对工作自动化，可以用中文来信，写一行虚构数据、预期结果和使用频率即可。请勿发送真实客户资料、密码或支付信息。

<sub>Created with AI assistance. We ran these examples locally with synthetic inputs.</sub>
