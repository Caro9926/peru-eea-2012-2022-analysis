# 📊 EEA Peru 2012–2022  
**Understanding the Peruvian Annual Economic Survey (Encuesta Económica Anual)**  

This repository compiles resources, scripts, and documentation to work with the **Peruvian Annual Economic Survey (EEA)** from 2012 to 2022.  

Its goal is to make it easier to **explore, clean, merge, and analyze** a dataset that is… let’s be honest… not very user-friendly at first 😅  

---

## 🧠 Repository Structure

The repository is organized into three main folders:

### 📁 `Excel/`
📌 *Survey map*

- Contains an Excel file with:
  - 📄 Complete list of all `.csv` files from the EEA  
  - 🧩 Identification of survey modules  
- Helps you understand:
  - What modules exist  
  - How they are named
  - Type of file
👉 Think of it as your **survival guide** to navigate the dataset.

---

### 🐍 `Python/`
📌 *Exploration and connections between modules*

- Python scripts to:
  - 🔍 Identify key relationships across `.csv` files  
  - 🔗 Detect common variables (IDs, keys)  
  - 🧠 Understand the relational structure of the survey  

💡 Useful for:
- Mapping how modules connect before merging  
- Avoiding painful merge errors  

---

### 📊 `STATA/`
📌 *Building the analytical dataset*

- Stata scripts to:
  - 🧱 Clean and preprocess data  
  - 🔗 Merge survey modules  
  - 📈 Perform descriptive and exploratory analysis  

💡 This is where:
- Everything comes together  
- And real analysis begins  

---

## ⚙️ Suggested Workflow

To avoid unnecessary suffering, follow this order:

1. 📁 **Review Excel**  
   → Understand modules and structure  

2. 🐍 **Explore with Python**  
   → Identify keys and relationships  

3. 📊 **Process in Stata**  
   → Merge datasets and analyze  

---

## 🎯 Purpose

- Reduce the learning curve of the EEA  
- Standardize cleaning and merging processes  
- Facilitate its use in:
  - 📚 Academic research  
  - 📊 Applied data analysis  
  - 🏛️ Public policy evaluation  

---

## ⚠️ Important Note

The EEA is a complex dataset:
- Multiple modules  
- Non-intuitive structure  
- Keys that are not always obvious  

👉 This repository is designed to help solve those challenges.

---

## 🚀 Future Improvements

- [ ] Documentation of key variables  
- [ ] Automated full integration scripts  
- [ ] Replicable analysis examples  
- [ ] Exploratory dashboard  

---

## 🤝 Contributions

If you improve something, document a module better, or save someone from spending 3 hours debugging a merge, you're already making a meaningful contribution  

---
