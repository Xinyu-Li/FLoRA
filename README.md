

# FLoRA engine: Using Analytics to Measure and Facilitate Learners' own Regulation Activities

## Introduction

FLoRA is a research project aimed at facilitating self-regulation in learning. "Learning to learn" – the ability to monitor and adapt one's learning process productively – is a key competence formulated by the European Parliament (2006) and increasingly a central focus of education. Prior research has shown that self-regulated learning (SRL) leads to better learning performance.

This research collaboration aims to enhance the support provided to students by: i) improving unobtrusive trace data collection and machine learning techniques to gain a better understanding and measurement of SRL processes, and ii) using these new insights to facilitate students' SRL by providing personalized support empowered by large language models (LLMs) such as ChatGPT.

FLoRA has been applied to many learning settings, including reflective writing tasks, academic writing studies, and role-play scenarios using LLMs to support apprenticeship training.


For more details and the latest updates, please visit the FLoRA website.

## FLoRA website
https://www.floraengine.org/home

## Project Documentation

The repository also includes the following Markdown documents:

- `SQL_FILES_MIGRATION_SUMMARY.md` - Summarizes the migration of SQL initialization files into `src/main/resources/sql/` so they can be packaged inside the application JAR.
- `DATABASE_INITIALIZATION.md` - Explains the automatic database initialization workflow, including auto-creation of the `flora_annotation` and `moodle` databases when they do not exist, configuration options, SQL file lookup order, and troubleshooting guidance.
- `SOFTWARE_REQUIREMENTS.md` - Lists the main software prerequisites and setup notes for running and developing the FLoRA Backend application.
- `PYTHON_SOFTWARE_REQUIREMENTS.md` - Provides deployment and dependency guidance for the Python-based chat services, including required packages, language models, and environment variables.


## Contact
If you have any questions or suggestions, please contact us at xinyu.li1@monash.edu<br>

<strong>Please cite our work if you use our open source code.</strong>

@article{li2025floraengine,<br>
&emsp;&emsp;title={The FLoRA Engine: Using Analytics to Measure and Facilitate Learners' own Regulation Activities},<br>
&emsp;&emsp;author={Li, Xinyu and Fan, Yizhou and Li, Tongguang and Raković, Mladen and Singh, Shaveen and van der Graaf, 
&emsp;&emsp;Joep and Lim, Lyn and Moore, Johanna and Molenaar, Inge and Bannert, Maria and Ga\v{s}evi\'{c}, Dragan},<br>
&emsp;&emsp;journal={Journal of Learning Analytics},<br>
&emsp;&emsp;year={2025}<br>
}
<br>
@article{li2025flora,<br>
&emsp;&emsp;title={FLoRA: An Advanced AI-powered Engine to Facilitate Hybrid Human-AI Regulated Learning},<br>
&emsp;&emsp;author={Li, Xinyu and Li, Tongguang and Yan, Lixiang and Li, Yuheng and Zhao, Linxuan and Raković, Mladen and 
&emsp;&emsp;Molenaar, Inge and Ga\v{s}evi\'{c}, Dragan and Fan, Yizhou},<br>
  &emsp;&emsp;journal = {Computers \& Education},<br>
  &emsp;&emsp;volume = {243},<br>
  &emsp;&emsp;pages = {105527},<br>
  &emsp;&emsp;issn = {0360-1315},<br>
  &emsp;&emsp;doi = {10.1016/j.compedu.2025.105527},<br>
&emsp;&emsp;year={2026}<br>
}
