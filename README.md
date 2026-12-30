# Retail onboarding and uniform inventory

[Download the Excel workbook](https://github.com/Nand-Vaghasiya/Retail-HR-operations/raw/refs/heads/main/Retail_Onboarding.xlsx)

A store has 16 shirts left and 12 new starters waiting for one. Can everyone get the right size? Only one medium is available for three people. The workbook flags the shortage and calculates how many shirts to order for each size.

The example uses 24 fictional staff IDs across four store teams. It records verification status without storing names, document numbers or scans.

## Review the joining list

Open **Onboarding** in Excel. Blue text marks editable fields. The review date in B4 is 30 December 2026. The start date is the deadline for each record.

1. Filter **Timing** to **Overdue**. Four records need attention. Filter **Owner** to see which coordinator is responsible.
2. Clear the filters and find **ST-115**. Change **ID check** to **Verified**. The next task changes to **Check joining form**.
3. Mark the joining form as **Verified**. Induction is already complete, so **Issue shirt** is the remaining task. Change **Issued** to **Yes** to complete the record and update stock.

![Onboarding sheet with owners, pending checks and next tasks](docs/onboarding.png)

## Reconcile uniform stock

Each starter needs one shirt. **Uniforms** counts issued and pending shirts by size. Enter opening stock, receipts and the desired buffer for each size. The order quantity covers the gap between stock on hand and pending requests plus the buffer.

![Inventory by size with a medium shortage and two low buffers](docs/uniforms.png)

In the original example, the order is **six shirts**. Four mediums cover two missing shirts and a buffer of two. One small and one extra large restore those buffers. Enter four additional medium shirts in **Received** by changing C9 from 2 to 6. The medium order falls to zero.

## Check the figures

| Original workbook | Expected result |
| --- | --- |
| Joining records | 9 complete, 4 overdue, 3 due today, 8 upcoming |
| Shirts | 28 available before issue, 12 issued, 16 on hand |
| Order | 1 small, 4 medium, 1 extra large |

Try a duplicate staff ID or clear an opening quantity. The order summary changes to **Review** until the error is corrected. The workbook covers rows 7–30 and assumes one shirt per person. It uses Excel formulas, filters, drop-down lists and conditional formatting without macros.

[MIT license](LICENSE)
