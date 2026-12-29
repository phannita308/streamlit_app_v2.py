import streamlit as st

# -------------------------
# ตั้งค่าหน้าเว็บ
# -------------------------
st.set_page_config(
    page_title="NICU KPI Dashboard",
    page_icon="👶",
    layout="wide",
    initial_sidebar_state="expanded"
)

# -------------------------
# CSS
# -------------------------
st.markdown("""
<style>

.stApp{
    background-color:#F4F8FB;
}

.title{
    color:#1565C0;
    font-size:38px;
    font-weight:bold;
}

.subtitle{
    color:gray;
    font-size:18px;
}

</style>
""",unsafe_allow_html=True)

# -------------------------
# Header
# -------------------------

st.markdown("""
<div class="title">

👶 NICU KPI DIGITAL DASHBOARD

</div>

<div class="subtitle">

Thasala Hospital

</div>

<hr>

""",unsafe_allow_html=True)
# -------------------------
# Sidebar
# -------------------------

with st.sidebar:

    st.image(
        "https://img.icons8.com/color/96/hospital.png",
        width=90
    )

    st.title("NICU")

    page = st.radio(

        "เมนู",

        [

            "🏠 Dashboard",

            "📊 Productivity",

            "👶 Quality",

            "📈 Trend",

            "📋 Reports"

        ]

    )
st.markdown("## KPI Summary")

col1,col2,col3,col4=st.columns(4)

col1.metric("KPI ทั้งหมด","10")

col2.metric("ผ่าน","8")

col3.metric("เฝ้าระวัง","1")

col4.metric("ไม่ผ่าน","1")
