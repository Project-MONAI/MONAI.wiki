# MONAI Deploy Working Group

MONAI Deploy aims to become the de-facto standard for developing, packaging, testing, deploying and running medical AI applications in clinical production.

# Expanding MONAI to cover the "end-to-end AI lifecycle"

Project MONAI was created with the goal of “accelerating the pace of research and development by providing a common software foundation and a vibrant community for medical imaging deep learning”. 

There is a lot of research in the development and training of AI models by data science teams across the world, and the discipline is becoming mature thanks to initiatives like MONAI. 

But in order to realize the value of all that effort and investments, the medical community has to naturally evolve to put all that new innovation seamlessly integrated within the different clinical workflows and systems, supporting and augmenting physicians, and freeing up their time to spend more time providing care to patients. That jump today is simply too high, almost a leap of blind faith. When we are talking about people’s lives, disease detection, diagnosis and treatment, not knowing how the results will affect care is simply unacceptable.

Therefore, we see an opportunity to create a set of intermediate steps, where researchers and physicians can build confidence in the techniques and approaches used with AI, deploy and connect with their research medical devices and systems in a controlled environment (i.e. Research PACS), and consume the results they need at the speed they are ready to, iterating over time until the overall AI inference infrastructure is ready to move to clinical environments, with a high certainty the transition will go smoothly. 

We would love project MONAI to be the community where this idea develops, expanding its scope from AI from model training to QA evaluation first, and then to clinical deployments.

[MONAI Deploy WG - scope diagram](https://drive.google.com/file/d/1H18VuhgIBfgSisFFyWURbv7dzEXSxy1s/view?usp=sharing)

# Focus

MONAI Deploy builds on the foundation set by [MONAI](https://github.com/Project-MONAI/MONAI/).  

Where **MONAI** is focused on training and creating models, **MONAI Deploy** is focused on defining the journey from research innovation to clinical production environments in hospitals. Our guiding principles are:
- Implementation mindset. Create tangible assets: tools, applications and demos/prototypes.
- Radiology first, then other modalities like Pathology.
- Interoperability with clinical systems. Starting with DICOM, then FHIR.
- Central repository to facilitate collaboration among institutions.

## Status

MONAI Deploy was released at **MICCAI 2021** and was part of the [**MONAI 2021 Bootcamp**](https://www.gpuhackathons.org/event/monai-miccai-bootcamp-2021). Since then we have released several versions of some of the sub-systems, while others are being actively developed. Please check out the next section.

## Sub-systems
First versions include:
- [**MONAI Application Package (MAP)**](https://github.com/Project-MONAI/monai-deploy/blob/main/guidelines/monai-application-package.md) - defines how applications can be packaged.
    and distributed amongst MONAI Working Group member organizations.
- [**MONAI Deploy App SDK**](https://github.com/Project-MONAI/monai-deploy-app-sdk) - set of development tools to create MAPs out of MONAI / Pytorch models.

Future versions will include:
- [**MONAI Deploy Informatics Gateway**](https://github.com/Project-MONAI/monai-deploy-informatics-gateway) - I/0 for DICOM and FHIR.
- [**MONAI Deploy Workflow Manager**](https://github.com/Project-MONAI/monai-deploy-workload-manager) - Orchestrates what has to be executed based on the [**clinical workflow specification**](https://github.com/Project-MONAI/monai-deploy-workflow-manager/blob/main/guidelines/mwm-workflow-spec.md) and incoming requests.
- [**MONAI Deploy App Server**](https://github.com/Project-MONAI/monai-deploy-app-server) - Server environment which can run MONAI Applications (MAPs).

## Community

To participate, please join the MONAI Deploy WG weekly meetings on the [calendar](https://calendar.google.com/calendar/u/0/embed?src=c_954820qfk2pdbge9ofnj5pnt0g@group.calendar.google.com&ctz=America/New_York). All the recordings and meeting notes since day zero can be found at [MONAI Deploy WG master doc](https://docs.google.com/document/d/1fzG3z7TxB9SzWdfqsApAMFrM91nHfYiISnSz4QHJHrM/)

Join our [Slack channel](https://forms.gle/QTxJq3hFictp31UM9) or join the conversation on Twitter [@ProjectMONAI](https://twitter.com/ProjectMONAI).

Ask and answer questions over on [MONAI Deploy's GitHub Discussions tab](https://github.com/Project-MONAI/monai-deploy/discussions) or [MONAI's GitHub Discussions tab](https://github.com/Project-MONAI/MONAI/discussions).

# Members
**Group Leads**
1. Haris Shuaib (Guy’s & St Thomas NHS Foundation Trust)
2. David Bericat (NVIDIA)

**Working Group institutions**

KCL, GSTT, AI Centre, Answer Digital, Mayo Jacksonville, Vanderbilt, MGB, UCSF, UCSD, DKFZ, Stanford, NIH, Kitware, IBM, Quantiphi, VA, Philips, Nuance, IHU, MeThinks, NVIDIA

# Meeting Notes
[MONAI Deploy WG - master doc](https://docs.google.com/document/d/1fzG3z7TxB9SzWdfqsApAMFrM91nHfYiISnSz4QHJHrM/edit?usp=sharing)



