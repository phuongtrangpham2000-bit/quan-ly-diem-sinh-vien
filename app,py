import streamlit as st
import pandas as pd
import matplotlib.pyplot as plt

# Cấu hình trang
st.set_page_config(page_title="Quản lý điểm sinh viên", layout="centered")

# Tiêu đề chính
st.title("QUẢN LÝ ĐIỂM SINH VIÊN")

# 1. Tạo dữ liệu DataFrame
data = {
    'Họ và tên': ['An', 'Bình', 'Chi', 'Dũng', 'Hà', 'Lan', 'Minh', 'Nam', 'Phúc', 'Trang'],
    'Chuyên cần': [8.0, 8.5, 7.0, 9.5, 7.5, 6.0, 9.0, 7.0, 8.0, 9.5],
    'Giữa kỳ':    [7.5, 8.0, 6.5, 9.0, 7.0, 5.5, 8.5, 6.5, 7.5, 9.0],
    'Cuối kỳ':    [7.8, 8.5, 6.5, 9.0, 7.2, 6.0, 8.8, 7.2, 7.5, 9.5]
}
df = pd.DataFrame(data)

# 2. Tính điểm tổng kết
df['Tổng kết'] = (0.2 * df['Chuyên cần'] + 0.3 * df['Giữa kỳ'] + 0.5 * df['Cuối kỳ']).round(2)

# 3. Xếp loại sinh viên
def xep_loai(diem):
    if diem >= 8.5:
        return 'Giỏi'
    elif diem >= 7.0:
        return 'Khá'
    elif diem >= 5.0:
        return 'Trung bình'
    else:
        return 'Yếu'

df['Xếp loại'] = df['Tổng kết'].apply(xep_loai)

# Hiển thị bảng điểm
st.subheader("1. Bảng điểm sinh viên")
st.dataframe(df, use_container_width=True, hide_index=True)

# 4. Thống kê
st.subheader("2. Thống kê lớp học")
diem_tb = df['Tổng kết'].mean()
sv_max = df.loc[df['Tổng kết'].idxmax()]
sv_min = df.loc[df['Tổng kết'].idxmin()]
so_dat = (df['Tổng kết'] >= 5.0).sum()

col1, col2 = st.columns(2)
with col1:
    st.metric("Điểm trung bình lớp", f"{diem_tb:.2f}")
    st.metric("Số sinh viên đạt (≥ 5.0)", f"{so_dat}/{len(df)}")
with col2:
    st.metric("Điểm cao nhất", f"{sv_max['Tổng kết']} ({sv_max['Họ và tên']})")
    st.metric("Điểm thấp nhất", f"{sv_min['Tổng kết']} ({sv_min['Họ và tên']})")

# 5. Tra cứu điểm từng sinh viên (Selectbox)
st.subheader("3. Tra cứu điểm sinh viên")
ten_sv = st.selectbox("Chọn sinh viên:", df['Họ và tên'])
sv_chon = df[df['Họ và tên'] == ten_sv].iloc[0]

st.info(
    f"**Họ và tên:** {sv_chon['Họ và tên']}  \n"
    f"- **Chuyên cần:** {sv_chon['Chuyên cần']}  \n"
    f"- **Giữa kỳ:** {sv_chon['Giữa kỳ']}  \n"
    f"- **Cuối kỳ:** {sv_chon['Cuối kỳ']}  \n"
    f"- **Tổng kết:** {sv_chon['Tổng kết']}  \n"
    f"- **Xếp loại:** {sv_chon['Xếp loại']}"
)

# 6. Biểu đồ cột
st.subheader("4. Biểu đồ điểm tổng kết")
fig, ax = plt.subplots(figsize=(8, 4.5))
ax.barh(df['Họ và tên'][::-1], df['Tổng kết'][::-1], color='#4f9df7')
ax.set_title('Biểu đồ điểm tổng kết của 10 sinh viên', fontsize=12, fontweight='bold')
ax.set_xlabel('Điểm tổng kết')
ax.set_xlim(0, 10)
ax.grid(axis='x', linestyle='--', alpha=0.6)
st.pyplot(fig)

# Thông tin người tạo ở cuối trang (cỡ chữ nhỏ)
st.markdown("---")
st.caption("Người thực hiện: Phạm Thị Phương Trang | MSSV: 049308010402")
