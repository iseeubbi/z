# Phao code nhanh WinForms — bản không Database

## Cấu hình DataGridView

```csharp
dgv.ReadOnly = true;
dgv.AllowUserToAddRows = false;
dgv.AllowUserToDeleteRows = false;
dgv.SelectionMode = DataGridViewSelectionMode.FullRowSelect;
dgv.MultiSelect = false;
dgv.AutoSizeColumnsMode = DataGridViewAutoSizeColumnsMode.Fill;
```

## Tạo DataTable

```csharp
private DataTable table;

private DataTable CreateTable()
{
    DataTable t = new DataTable("Items");
    t.Columns.Add("STT", typeof(int));
    t.Columns.Add("Mã", typeof(string));
    t.Columns.Add("Tên", typeof(string));
    t.Columns.Add("Số lượng", typeof(int));
    t.Columns.Add("Đơn giá", typeof(decimal));
    t.Columns.Add("Thành tiền", typeof(decimal));
    return t;
}

private void Form_Load(object sender, EventArgs e)
{
    table = CreateTable();
    dgv.DataSource = table;
}
```

## Thêm dòng

```csharp
table.Rows.Add(
    table.Rows.Count + 1,
    txtMa.Text.Trim(),
    txtTen.Text.Trim(),
    (int)nudSoLuong.Value,
    donGia,
    donGia * nudSoLuong.Value);
```

## CellClick an toàn

```csharp
private int selectedIndex = -1;

private void dgv_CellClick(object sender, DataGridViewCellEventArgs e)
{
    if (e.RowIndex < 0 || e.RowIndex >= table.Rows.Count) return;

    selectedIndex = e.RowIndex;
    DataRow row = table.Rows[selectedIndex];
    txtMa.Text = Convert.ToString(row["Mã"]);
    txtTen.Text = Convert.ToString(row["Tên"]);
}
```

## Sửa dòng

```csharp
if (selectedIndex < 0)
{
    MessageBox.Show("Hãy chọn dòng cần sửa");
    return;
}

DataRow row = table.Rows[selectedIndex];
row["Mã"] = txtMa.Text.Trim();
row["Tên"] = txtTen.Text.Trim();
```

## Xóa dòng và đánh lại STT

```csharp
table.Rows.RemoveAt(selectedIndex);
for (int i = 0; i < table.Rows.Count; i++)
    table.Rows[i]["STT"] = i + 1;
selectedIndex = -1;
```

## Bắt chỉ nhập số

```csharp
private void OnlyDigits_KeyPress(object sender, KeyPressEventArgs e)
{
    if (!char.IsControl(e.KeyChar) && !char.IsDigit(e.KeyChar))
        e.Handled = true;
}
```

## ComboBox cha - con

```csharp
private void cboKhoa_SelectedIndexChanged(object sender, EventArgs e)
{
    cboLop.Items.Clear();
    if (cboKhoa.Text == "CNTT")
        cboLop.Items.AddRange(new object[] { "64CNTT1", "64CNTT2" });
}
```

## Lưu XML

```csharp
XmlTableStore.Save(table, "du_lieu.xml");
table = XmlTableStore.Load("du_lieu.xml", "Items") ?? CreateTable();
dgv.DataSource = table;
```
