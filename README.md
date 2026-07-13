import streamlit as st
import pandas as pd
import plotly.express as px

st.set_page_config(page_title="JAMB/WAEC Analyzer", layout="wide")
st.title("📊 JAMB/WAEC Performance Analyzer")
st.caption("Analyze student results and predict admission chances")

# Grade to point mapping
grade_points = {"A1":9, "B2":8, "B3":7, "C4":6, "C5":5, "C6":4, "D7":3, "E8":2, "F9":1}

uploaded_file = st.file_uploader("Upload your results CSV", type=["csv"])

if uploaded_file is not None:
    df = pd.read_csv(uploaded_file)

    # Convert grades to points
    subjects = ['english','math','biology','chemistry','physics','government']
    for sub in subjects:
        df[f"{sub}_point"] = df[sub].map(grade_points)

    df['total_waec_points'] = df[[f"{s}_point" for s in subjects]].sum(axis=1)
    df['avg_score'] = df[subjects].apply(lambda x: x.map(grade_points)).mean(axis=1)

    col1, col2, col3 = st.columns(3)
    col1.metric("Total Students", len(df))
    col2.metric("Avg JAMB Score", round(df['jamb_score'].mean()))
    col3.metric("Avg WAEC Points", round(df['total_waec_points'].mean(),1))

    st.subheader("📈 Subject Performance")
    avg_grades = df[[f"{s}_point" for s in subjects]].mean()
    avg_grades.index = subjects
    fig = px.bar(avg_grades, x=avg_grades.index, y=avg_grades.values,
                 labels={'x':'Subject', 'y':'Average Grade Point'})
    st.plotly_chart(fig, use_container_width=True)

    st.subheader("🎯 Admission Predictor")
    st.write("Rule: JAMB >= 200 AND Avg WAEC >= C4")
    df['admission_chance'] = df.apply(
        lambda row: "High" if row['jamb_score'] >= 200 and row['avg_score'] >= 6 else "Low", axis=1
    )
    st.dataframe(df[['name','jamb_score','total_waec_points','admission_chance']])

    st.subheader("⚠️ Students Needing Help")
    weak = df[df['avg_score'] < 5]
    st.dataframe(weak[['name','school','avg_score']])

else:
    st.info("Upload the CSV file above to start analyzing")
