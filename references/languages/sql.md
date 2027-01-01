# SQL: one row per customer order

Identify the engine and version from deployment settings, migrations and the calling driver. Match that combination for quoting, pagination, date arithmetic and binding. Native examples include SQL Server `@CustomerId`, PostgreSQL `$1`, Oracle `:CustomerId`, MySQL prepared statements `?` and SQLite `:CustomerId`. Drivers may translate markers. Check name versus position and bind values with the column's type. Map sort choices to approved expressions; never splice input into SQL.

```sql
-- SQL Server
-- #region Customer orders
-- Purpose           : Get one customer's orders, newest first.
-- Result            : One row per order. No rows when the customer has no orders.
-- Parameters        : @CustomerId = the customer whose history is shown.
-- Example           : CustomerId 7 returns Andi's orders, latest on top.
-- Daily Explanation : Look through one person's shopping receipts, newest first.
SELECT orders.OrderId,
       orders.OrderDate,
       customers.CustomerName
FROM Orders AS orders
-- Add the customer name shown beside each order.
INNER JOIN Customers AS customers
    ON customers.CustomerId = orders.CustomerId
-- Keep other customers' orders out of this history.
WHERE orders.CustomerId = @CustomerId
-- Show the latest order first and use OrderId to keep same-date orders stable.
ORDER BY orders.OrderDate DESC, orders.OrderId DESC;
-- #endregion
```

This assumes a globally unique customer key and an authorized customer selection. For tenant-local keys, include the tenant in both the join and the access filter. Use explicit columns, descriptive aliases and one clause per line. Keep ordering in the outer query.

If totals are needed, a common table expression (CTE) can group lines by order before joining. A direct join repeats orders; `DISTINCT` can hide that mistake. Skip the CTE for the simple lookup above.

With equal dates, expect 1002 before 1001, no orders for customer 8 in customer 7's result, and no rows for an empty history. For more joins, use [the 5× query check](../database/query-growth.md).

## Comment a query part by part

Explain what each part contributes, not its syntax. “Pertahankan order yang belum pernah dibayar” is useful; “Left join ke Payments” is not. A CTE comment also covers the `GROUP BY` inside it. Comment a column only when its formula or status code is unclear.

Comments separate the parts, so leave no blank lines inside the region. Use a semicolon only to end a statement, never inside a comment you write.

```sql
-- SQL Server
-- #region Daftar order yang belum lunas
-- Tujuan                 : Menampilkan order selesai yang masih punya sisa tagihan, untuk ditindaklanjuti tim penagihan.
-- Hasil                  : Satu baris = satu order. Order lunas tidak muncul.
-- Parameter              : @StartDate = awal periode (termasuk).
--                          @EndDate   = akhir periode (tidak termasuk).
-- Contoh                 : Order 101 bernilai 500.000 dan sudah dibayar 200.000, maka tampil dengan sisa 300.000.
-- Penjelasan sehari-hari : Seperti pemilik warung memeriksa buku utang, yang sudah lunas dilewati,
--                          yang masih kurang dicatat sisanya.
-- Batasi order sejak awal agar bagian berikutnya hanya menghitung order dalam periode ini.
WITH SelectedOrders AS (
    SELECT o.OrderId, o.CustomerId, o.OrderDate
    FROM dbo.Orders AS o
    WHERE o.Status = 'COMPLETED'
      AND o.OrderDate >= @StartDate
      AND o.OrderDate < @EndDate
),
-- Hitung nilai tagihan, satu total per order.
OrderTotals AS (
    SELECT l.OrderId, SUM(l.Quantity * l.UnitPrice) AS TotalAmount
    FROM dbo.OrderLines AS l
    INNER JOIN SelectedOrders AS so ON so.OrderId = l.OrderId
    GROUP BY l.OrderId
),
-- Hitung pembayaran secara terpisah dari item,
-- agar nominal tidak berlipat saat order punya banyak item dan banyak pembayaran.
PaymentTotals AS (
    SELECT p.OrderId, SUM(p.Amount) AS PaidAmount
    FROM dbo.Payments AS p
    INNER JOIN SelectedOrders AS so ON so.OrderId = p.OrderId
    GROUP BY p.OrderId
)
-- Sajikan identitas order, total, dan sisa tagihan.
SELECT
    so.OrderId,
    c.CustomerName,
    so.OrderDate,
    ot.TotalAmount,
    COALESCE(pt.PaidAmount, 0) AS PaidAmount,
    ot.TotalAmount - COALESCE(pt.PaidAmount, 0) AS OutstandingAmount
FROM SelectedOrders AS so
-- Ambil nama customer untuk keperluan penagihan.
INNER JOIN dbo.Customers AS c ON c.CustomerId = so.CustomerId
-- Order tanpa item tidak punya nilai tagihan, sehingga tidak ikut tampil.
INNER JOIN OrderTotals AS ot ON ot.OrderId = so.OrderId
-- Pertahankan order yang belum pernah dibayar.
LEFT JOIN PaymentTotals AS pt ON pt.OrderId = so.OrderId
-- Sisakan hanya order yang belum lunas.
WHERE ot.TotalAmount > COALESCE(pt.PaidAmount, 0)
-- Dahulukan order terlama, lalu pakai OrderId agar urutan konsisten pada tanggal yang sama.
ORDER BY so.OrderDate, so.OrderId;
-- #endregion
```

## Annotate an existing query

Add the header and part comments without changing what the database executes.

- **Keep the code:** preserve every token, literal, hint, alias, letter case and clause order, even if the query looks wrong or slow. Don't add a missing semicolon. Keep useful existing comments instead of stacking another above them.
- **Whitespace:** remove blank lines only outside string literals. A blank line inside a literal or dynamic SQL is data.
- **Describe what it does now:** the comments must match the actual behavior, including a surprising one. Don't describe the intended rule as if it already worked.
- **Don't guess:** read callers and schema for the purpose and status codes. If `Status = 2` is undocumented, say its meaning is unconfirmed and ask.
- **Embedded SQL:** if the host code joins fragments without line breaks, a `--` comment disables the rest of the query. Put the explanation in host-language comments above the string instead.
- **Report separately:** list suspected bugs, duplicate rows and slow parts in the response. Don't fix them without a request.

Before finishing, compare both versions with comments removed and whitespace collapsed outside literals. They must be identical. Editing the file does not authorize running it or altering the stored object in a database.

## Annotate a database object

Stored procedures, views, functions, triggers and other scripts follow every rule above. Use one region per object. Inside it, comment each logical block (validation, transaction, data change, error path), then the parts of any multi-part query in that block. Don't nest regions.

| Object | `Result` describes | Also document |
| --- | --- | --- |
| Stored procedure | Each result set, output parameter and return code | `Parameters` with defaults, `Data changes`, what a failure rolls back |
| View | What one row means and which rows are left out | Where a caller could misread a column or duplicate rows |
| Scalar function | The returned value, including when it is `NULL` | `Parameters` |
| Table-valued function | What one row means | `Parameters` |
| Trigger | No result set, unless it returns one | `Fires on` (Indonesian: `Pemicu`) with the table and event, `Data changes`, behavior when one statement affects many rows |
| Other script or job step | The state it leaves behind | `Data changes`, whether running it twice is safe |

`Data changes` lists the tables written and what changes in them. Omit it for read-only objects.

- **Placement on SQL Server:** put the header directly above `CREATE` or `ALTER`, after the preceding `GO`, so it is stored with the object. Put `-- #endregion` after the last statement, before the next `GO`. A header above that earlier `GO` is not stored.
- **Other engines:** confirm that the engine keeps comments in that position. PostgreSQL rebuilds view definitions without them, so the source file remains the documented copy.
- **Keep the definition:** preserve `CREATE` or `ALTER`, `SET` options, `WITH` options, parameter order, defaults, types and permissions. Keep each `GO` alone on its line, and never put a line containing only `GO` in a comment.
- **Dynamic SQL:** comment above the string and its execution, not inside the literal.

```sql
-- SQL Server
SET QUOTED_IDENTIFIER ON
GO
-- #region Pembatalan order
-- Tujuan                 : Membatalkan order yang belum diproses dan mengembalikan stoknya.
-- Hasil                  : Return code 0 = berhasil, 1 = order tidak ada atau statusnya bukan NEW.
-- Parameter              : @OrderId     = order yang dibatalkan.
--                          @CancelledBy = pelaku pembatalan, default SYSTEM.
-- Perubahan data         : dbo.Orders (status dan pelaku), dbo.Products (stok bertambah).
-- Contoh                 : Order 101 berstatus NEW berisi 2 unit produk A, maka order batal dan stok A bertambah 2.
-- Penjelasan sehari-hari : Seperti membatalkan titipan di toko, barang dikembalikan ke rak
--                          dan nota dicoret. Nota yang sudah dicoret tidak diproses lagi.
create procedure dbo.CancelOrder @OrderId int, @CancelledBy varchar(50) = 'SYSTEM'
as
begin
    set nocount on
    -- Status dan stok harus berubah bersama, sehingga error membatalkan keduanya.
    set xact_abort on
    begin tran
    -- Syarat status NEW mencegah stok dikembalikan dua kali saat pembatalan diulang.
    update dbo.Orders
    set Status = 'CANCELLED', CancelledBy = @CancelledBy
    where OrderId = @OrderId and Status = 'NEW'
    -- Hentikan tanpa menyentuh stok jika tidak ada order yang memenuhi syarat.
    if @@rowcount = 0
    begin
        rollback tran
        return 1
    end
    -- Kembalikan barang dari order ini ke stok.
    update p
    set p.Stock = p.Stock + l.Quantity
    from dbo.Products p
    -- Jumlahkan per produk agar produk yang muncul di beberapa baris dikembalikan seluruhnya.
    inner join (
        select ProductId, sum(Quantity) Quantity
        from dbo.OrderLines
        where OrderId = @OrderId
        group by ProductId
    ) l on l.ProductId = p.ProductId
    commit tran
    return 0
end
-- #endregion
GO
```
