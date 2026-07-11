# Medical Insurance Prediction — Deploy

This is a Streamlit app that predicts medical insurance charges using a pre-trained model.

Quick local run:

```bash
pip install -r requirements.txt
streamlit run app.py
```

Build and run with Docker:

```bash
docker build -t medical-insurance-app .
docker run -p 8501:8501 medical-insurance-app
```

Notes:
- Ensure `insurance_model.pkl` is present in the project root (it is included here).
- For cloud deployment, use any container host (Render, Fly.io, AWS ECS, Azure Container Instances) or Streamlit Community Cloud (create a repo and deploy). 