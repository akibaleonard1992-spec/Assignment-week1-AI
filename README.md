# AI Use-Case Brief: Predicting Student Dropout Risk

- **The problem:** Secondary students in underserved communities may leave school early due to attendance, financial, or academic difficulties. This affects students, families, and schools, especially in communities with limited counseling resources.
- **Prediction:** The AI system would predict whether each student is likely to drop out before the end of the school year and identify a risk level so counselors can intervene early.
- **Data:** Needed data includes attendance, grades, assignment completion, school transfers, fee-payment delays, distance from school, and prior repeated grades. Data could come from anonymized school records, voluntary student or guardian surveys, and approved education-agency datasets.
- **Paradigm:** This is a **supervised classification** task because historical records provide known outcomes such as "dropout" or "completed." A binary or multi-class model can classify risk.
- **Risks:** The model could produce unfair results if it relies heavily on socioeconomic factors or if one school's data is unrepresentative, causing some students to receive less support or be stigmatized.
