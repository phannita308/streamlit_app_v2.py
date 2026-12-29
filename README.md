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
st.markdown("""

<style>

.card{

background:white;

padding:25px;

border-radius:18px;

box-shadow:0px 3px 10px rgba(0,0,0,0.08);

text-align:center;

margin-bottom:10px;

}

.number{

font-size:38px;

font-weight:bold;

color:#1565C0;

}

.label{

font-size:18px;

color:gray;

}

</style>

""",unsafe_allow_html=True)

c1,c2,c3,c4=st.columns(4)

with c1:

    st.markdown("""

    <div class="card">

    <div class="number">10</div>

    <div class="label">

    KPI ทั้งหมด

    </div>

    </div>

    """,unsafe_allow_html=True)

with c2:

    st.markdown("""

    <div class="card">

    <div class="number" style="color:green;">8</div>

    <div class="label">

    ผ่าน

    </div>

    </div>

    """,unsafe_allow_html=True)

with c3:

    st.markdown("""

    <div class="card">

    <div class="number" style="color:orange;">1</div>

    <div class="label">

    เฝ้าระวัง

    </div>

    </div>

    """,unsafe_allow_html=True)

with c4:

    st.markdown("""

    <div class="card">

    <div class="number" style="color:red;">1</div>

    <div class="label">

    ไม่ผ่าน

    </div>

    </div>

    """,unsafe_allow_html=True)
