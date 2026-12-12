\documentclass[letterpaper,10pt]{article}

\usepackage{latexsym}
\usepackage[empty]{fullpage}
\usepackage{titlesec}
\usepackage{marvosym}
\usepackage[usenames,dvipsnames]{color}
\usepackage{verbatim}
\usepackage{enumitem}
\usepackage[hidelinks]{hyperref}
\usepackage{fancyhdr}
\usepackage[english]{babel}
\usepackage{tabularx}

\definecolor{linkblue}{RGB}{31,74,186}
\hypersetup{colorlinks=true, urlcolor=linkblue, linkcolor=linkblue}

\pagestyle{fancy}
\fancyhf{}
\fancyfoot{}
\renewcommand{\headrulewidth}{0pt}
\renewcommand{\footrulewidth}{0pt}

\addtolength{\oddsidemargin}{-0.55in}
\addtolength{\evensidemargin}{-0.55in}
\addtolength{\textwidth}{1.1in}
\addtolength{\topmargin}{-.6in}
\addtolength{\textheight}{1.25in}

\urlstyle{same}
\raggedbottom
\raggedright
\setlength{\tabcolsep}{0in}

\titleformat{\section}{
  \vspace{-4pt}\scshape\raggedright\large
}{}{0em}{}[\color{black}\titlerule \vspace{-5pt}]

\setlist{itemsep=0pt, parsep=0pt, topsep=1pt, partopsep=0pt}
\newcommand{\resumeItem}[1]{\item{#1}}
\newcommand{\resumeSubheading}[4]{
  \vspace{-2pt}\item
    \begin{tabular*}{0.97\textwidth}[t]{l@{\extracolsep{\fill}}r}
      \textbf{#1} & #2 \\
      \textit{\small#3} & \textit{\small #4} \\
    \end{tabular*}\vspace{-1pt}
}
\newcommand{\resumeProjectHeading}[3]{
    \item
    \begin{tabular*}{0.97\textwidth}[t]{l@{\extracolsep{\fill}}r}
      \textbf{#1} & #2 \\
      \textit{\small #3} & \\
    \end{tabular*}\vspace{-1pt}
}
\newcommand{\resumeProjectHeadingCode}[4]{
    \item
    \begin{tabular*}{0.97\textwidth}[t]{l@{\extracolsep{\fill}}r}
      \textbf{#1} & #2 \\
      \textit{\small #3} & \href{#4}{[Code]} \\
    \end{tabular*}\vspace{-1pt}
}
\renewcommand\labelitemii{$\vcenter{\hbox{\tiny$\bullet$}}$}
\newcommand{\resumeSubHeadingListStart}{\begin{itemize}[leftmargin=0.15in, label={$\bullet$}]}
\newcommand{\resumeProjectListStart}{\begin{itemize}[leftmargin=0.15in, label={$\circ$}]}
\newcommand{\resumeSubHeadingListEnd}{\end{itemize}}
\newcommand{\resumeItemListStart}{\begin{itemize}[label={$\circ$}]}
\newcommand{\resumeStarListStart}{\begin{itemize}[label={$\ast$}]}
\newcommand{\resumeItemListEnd}{\end{itemize}\vspace{0pt}}

\begin{document}

%----------HEADING----------
\begin{center}
    {\Huge \scshape Sadaf Zehra} \\ \vspace{2pt}
    \href{mailto:sadafhussain636@gmail.com}{sadafhussain636@gmail.com} $|$ +92 331 2724602 $|$ Karachi, Pakistan \\
    \href{https://SadafZehra.github.io}{Website} $|$
    \href{https://www.linkedin.com/in/sadaf-zehra-796858230}{LinkedIn} $|$
    \href{https://github.com/SadafZehra}{GitHub} $|$
    \href{https://orcid.org/0009-0009-7530-9006}{ORCID: 0009-0009-7530-9006}
\end{center}

%-----------EDUCATION-----------
\section{Education}
  \resumeSubHeadingListStart
    \resumeSubheading
 {MS in Data Science}{Karachi, Pakistan}
      {NED University of Engineering and Technology}{Aug 2024 -- Jun 2026}
     
      \resumeItemListStart
        \resumeItem{CGPA: \textbf{3.81/4.00}}
        \resumeItem{Thesis: \href{https://github.com/SadafZehra/Few_Shot_Font_Generation_Using_Conditional_Variational_Autoencoder}{\textit{Few-Shot Font Generation Using Conditional Variational Autoencoder}}}
        \resumeItem{Supervisor: Dr. Muhammad Umer Farooq}
      \resumeItemListEnd
    \resumeSubheading
  {BS in Software Engineering}{Karachi, Pakistan}
      {University of Karachi}{Jan 2018 -- Dec 2021}
    
      \resumeItemListStart
        \resumeItem{CGPA: 3.53/4.00}
      \resumeItemListEnd
  \resumeSubHeadingListEnd

%-----------EXPERIENCE-----------
\section{Experience}
  \resumeSubHeadingListStart
    \resumeSubheading
      {FAST -- National University of Computer and Emerging Sciences (FAST-NUCES)}{Jan 2025 -- Present}
      {Lab Instructor, Computer Science}{Karachi, Pakistan}
      \resumeItemListStart
        \resumeItem{Teach labs for Artificial Intelligence, Database Systems, Computer Networks, Object-Oriented Programming and Computer Organization \& Assembly Language (COAL); write the lab manuals and design all lab tasks.}
        \resumeItem{Supervise and evaluate student course projects each semester; serve as a jury member for Final Year Project (FYP) evaluations.}
    \resumeItemListEnd
    \resumeSubheading
      {Bahria University}{Sep 2026 -- Present}
      {Visiting Faculty, Computer Science}{Karachi, Pakistan}
      \resumeItemListStart
        \resumeItem{Teach Machine Learning and Data Science labs; write lab manuals and tasks; supervise and evaluate student course projects.}
      \resumeItemListEnd
    \resumeSubheading
      {Aawaz Institute of Media \& Management Sciences (AIIMS)}{Jan 2024 -- Jun 2024}
      {Visiting Lecturer, Computer Science}{Karachi, Pakistan}
      \resumeItemListStart
        \resumeItem{Taught Compiler Construction and Data Structures.}
      \resumeItemListEnd
    \resumeSubheading
      {University of Karachi}{Jul 2023 -- Dec 2023}
      {Visiting Lecturer, Computer Science}{Karachi, Pakistan}
      \resumeItemListStart
        \resumeItem{Taught Introduction to Computer Science.}
      \resumeItemListEnd
    \resumeSubheading
      {Faralone Enterprises and Consultant}{Apr 2022 -- Nov 2023}
      {ServiceNow Intern, then ServiceNow Developer (from Jun 2022)}{Karachi, Pakistan}
      \resumeItemListStart
        \resumeItem{Worked on the ServiceNow platform.}
      \resumeItemListEnd
    \resumeSubheading
      {The Disrupt Labs}{Oct 2021 -- Mar 2022}
      {Computer Vision Intern}{Karachi, Pakistan}
      \resumeItemListStart
        \resumeItem{Built real-time computer vision models for factory camera images, including smoke detection, package detection, vehicle classification and QR code recognition.}
      \resumeItemListEnd
  \resumeSubHeadingListEnd

%-----------PUBLICATIONS-----------
\section{Publications}
  \begin{itemize}[leftmargin=0.15in, label={}]
    \item {[1]} \textbf{S. Zehra}, M. U. Farooq, M. Latif, and S. M. Khan, ``A Systematic Review of Explainable Machine Learning Models for Distributed Big Data Systems,'' \textit{Big Data and Cognitive Computing (MDPI)}, 2026. DOI: \href{https://doi.org/10.3390/bdcc10110389}{10.3390/bdcc10110389}
    \item {[2]} M. Khanum, \textbf{S. Zehra}, H. Ali, S. Rajput, and Q. Mahmood, ``Performance Analysis of Machine Learning Algorithms for Air Quality Index (AQI) Estimation,'' in \textit{Proc. International Conference of Frontiers of Engineering and Emerging Technologies (FET'26)}, IEEE, 2026. DOI: \href{https://doi.org/10.1109/FET68771.2026.11601421}{10.1109/FET68771.2026.11601421}
  \end{itemize}

%-----------PROFESSIONAL PROJECTS-----------
\section{Professional Projects}
  \resumeProjectListStart
    \resumeProjectHeadingCode
      {Industrial Smoke Detection: From Image Classification to Real-Time Localization}{Jan 2022 -- Mar 2022}
      {Tools: Python, PyTorch, YOLOv5, TensorFlow/Keras, EfficientNetB2, Roboflow, Data Annotation}{https://github.com/SadafZehra/SmokeDetection}
      \resumeStarListStart
        \resumeItem{Built the dataset from factory camera and Kaggle images.}
        \resumeItem{Manually annotated about 1,000 images with bounding boxes in Roboflow.}
        \resumeItem{First fine-tuned an ImageNet-pretrained EfficientNetB2 smoke / no-smoke classifier with data augmentation.}
        \resumeItem{Then trained a YOLOv5s detector to locate the smoke (3,816 training and 859 validation images).}
        \resumeItem{Reached 94.7\% mAP@0.5 (best epoch) at about 15 ms per image on a Tesla T4 GPU.}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {Real-Time Package Detection on an Industrial Line with YOLOv4-Tiny}{Nov 2021 -- Jan 2022}
      {Tools: Python, Darknet, YOLOv4-tiny, CUDA/cuDNN, Roboflow}{https://github.com/SadafZehra/BoxDetection}
      \resumeStarListStart
        \resumeItem{Fine-tuned a pretrained YOLOv4-tiny detector on a custom dataset of factory camera images.}
        \resumeItem{Built a full GPU training pipeline in Darknet.}
        \resumeItem{Reached 95.72\% mAP@0.50 (precision 1.00, recall 0.85, F1 0.92) with zero false positives.}
        \resumeItem{Ran at about 15.7 ms per image, fast enough for real-time monitoring.}
      \resumeItemListEnd
  \resumeSubHeadingListEnd

%-----------ACADEMIC PROJECTS-----------
\section{Academic Projects}
  \resumeProjectListStart
    \resumeProjectHeadingCode
      {MS Thesis: Few-Shot Font Generation Using Conditional Variational Autoencoder}{Aug 2025 -- Jun 2026}
      {Tools: Python, TensorFlow/Keras, Conditional VAE, Few-Shot Learning, SSIM}{https://github.com/SadafZehra/Few_Shot_Font_Generation_Using_Conditional_Variational_Autoencoder}
      \resumeStarListStart
        \resumeItem{Built FS-CVAE, a few-shot conditional VAE that generates a glyph of an unseen alphabet from five support samples.}
        \resumeItem{Used the mean of the support embeddings as the style vector; trained with 5-way 5-shot episodes on Omniglot.}
        \resumeItem{Used a 0.4 BCE + 0.2 MAE + 0.4 SSIM loss with KL annealing; ablations picked this loss and a latent size of 256.}
        \resumeItem{Reached mean SSIM 0.782 by comparing each generated glyph with a held-out real sample (659 unseen characters).}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {PatchGAN-Regularised Few-Shot CVAE for Rare-Class Skin Lesion Augmentation}{2026}
      {Tools: Python, PyTorch, Conditional VAE, PatchGAN, VGG16 Perceptual Loss, ResNet-18, HAM10000}{https://github.com/SadafZehra/PatchGAN-Regularised-Few-Shot-CVAE-for-Rare-Class-Skin-Lesion-Augmentation}
      \resumeStarListStart
        \resumeItem{Kept 5 training images each for the two rarest HAM10000 classes (dermatofibroma, vascular); split by lesion ID.}
        \resumeItem{Built plain FS-CVAE and a version with PatchGAN and VGG16 losses; each generated 300 images per class.}
        \resumeItem{A ResNet-18 trained on all real images judged fidelity: PatchGAN raised it 0\% to 67\% (DF), 31\% to 72\% (vascular).}
        \resumeItem{Trained a ResNet-18 on 5 training sets; generated images gave no measurable gain over augmentation.}
        \resumeItem{Rare recall: 16.7\% (5 real), 25.5\% (augmentation), 26.5\% (CVAE), 24.8\% (PatchGAN), 66.8\% (all real data).}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {Phantom Organs: Hallucinated Segmentations in Low-Label Abdominal CT}{2026}
      {Tools: Python, PyTorch, U-Net, Monte Carlo Dropout, NiBabel, Medical Segmentation Decathlon (Spleen CT)}{https://github.com/SadafZehra/Phantom-Organs-Hallucinated-Segmentations-in-Low-Label-Abdominal-CT}
      \resumeStarListStart
        \resumeItem{Asked how often a spleen segmentation model draws the organ on CT slices where it is not present.}
        \resumeItem{Trained a 2D U-Net with an organ-presence head on 2, 5, 10 or 31 labelled CT scans; tested on 10 new patients.}
        \resumeItem{Dice rose from 0.65 to 0.93 with more labels, but the best model still drew spleen on 3.8\% of organ-free slices.}
        \resumeItem{Model uncertainty (MC dropout) flagged these false slices with AUROC 0.81 (2 scans) to 0.93 (31 scans).}
        \resumeItem{A presence check cut false slices at every label level; with few labels it also removed some real organ slices.}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {LangFont: Language-Guided Few-Shot Font Generation with Diffusion}{2026}
      {Tools: Python, PyTorch, Stable Diffusion 1.5, LoRA (PEFT), CLIP, OpenCV, FID/KID}{https://github.com/SadafZehra/LangFont_FewShot_Font_Generation}
      \resumeStarListStart
        \resumeItem{Built LangFont: from 1 to 10 glyphs of an unseen font plus a short style phrase, it draws the missing characters.}
        \resumeItem{Rendered 300 Google Fonts; phrases like ``bold, rounded'' came from font category and OpenCV stroke measures.}
        \resumeItem{Fine-tuned Stable Diffusion 1.5 with LoRA; each reference glyph adds 8 style tokens next to the text tokens.}
        \resumeItem{Held out 30 font families (38 fonts); baseline: a CVAE trained from scratch on the same 262 fonts.}
        \resumeItem{FID fell from 184.6 (CVAE) to 54.1, but CVAE kept higher SSIM (0.818 vs 0.734); adding text to images gave no gain.}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {Cross-Site Attribution Consistency for Diabetic Retinopathy Screening}{2026}
      {Tools: Python, PyTorch, ResNet-50, Grad-CAM, Evidence-Map Model, APTOS 2019, IDRiD}{https://github.com/SadafZehra/Cross-Site-Attribution-Consistency-for-Diabetic-Retinopathy-Screening}
      \resumeStarListStart
        \resumeItem{Asked whether a DR model still looks at lesions when the fundus camera changes, not only whether accuracy holds.}
        \resumeItem{Trained ResNet-50 with Grad-CAM and an evidence-map ResNet-50 (logit = mean of its map) on APTOS 2019.}
        \resumeItem{On IDRiD (516 images) AUC dipped, but sensitivity fell 0.87 to 0.65 (Grad-CAM) and 0.92 to 0.81 (evidence map).}
        \resumeItem{On 81 lesion-masked images the top pixel hit a lesion in 53\% (evidence map) vs 37\% (Grad-CAM).}
        \resumeItem{Re-colouring images to IDRiD style changed both explanation maps by a similar amount (Spearman about 0.6).}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {Where Does the Retina Show Its Age? Interpretable Retinal Age Prediction}{2026}
      {Tools: Python, PyTorch, ResNet-50, Grad-CAM, Evidence-Map Model, ODIR-5K}{https://github.com/SadafZehra/Region-Resolved-Interpretable-Retinal-Age-Estimation-from-Fundus-Photographs}
      \resumeStarListStart
        \resumeItem{Asked whether eye disease makes the retina look older than the person (retinal age gap) and which regions show age.}
        \resumeItem{Trained a Grad-CAM ResNet-50 and an evidence-map regressor on 999 healthy ODIR-5K patients (200 for testing).}
        \resumeItem{MAE was about 6.8 years ($r=0.59$), no baseline model; gaps were corrected for regression to the mean, age and sex.}
        \resumeItem{Cataract (196 patients), AMD (162), drusen (113), glaucoma (201) looked 1.9--4.4 years older; hypertensive did not.}
        \resumeItem{Gap reached +4.3 to +4.6 years in proliferative DR.}
        \resumeItem{Blurring the top 5\% patches (evidence-map model) shifted predicted age 4.1 years, vs 1.2 for random patches.}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {When Examples Mislead: Few-Shot Prompting and Object Hallucination in Small VLMs}{2026}
      {Tools: Python, PyTorch, Hugging Face Transformers, Qwen2-VL-2B, SmolVLM, 4-bit Quantization, POPE}{https://github.com/SadafZehra/VLM_FewShot_POPE_Hallucination}
      \resumeStarListStart
        \resumeItem{Measured whether 0, 1, 3 or 5 in-context examples reduce object hallucination in small vision-language models.}
        \resumeItem{Ran Qwen2-VL-2B and SmolVLM (4-bit) on 900 balanced POPE questions; demos from 10 held-out images.}
        \resumeItem{Scored yes/no token probabilities; reported F1, hallucination rate, AUROC, bootstrap CIs, McNemar tests.}
        \resumeItem{At 5-shot, Qwen2-VL-2B hallucination rose 4.0\% to 26.2\%; F1 fell 0.832 to 0.761, AUROC 0.946 to 0.842.}
        \resumeItem{Drops were significant on popular and adversarial splits; SmolVLM grew over-cautious (recall 0.640 to 0.529).}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {Seeing with Words: Language-Guided Prototypes for One-Shot Recognition}{2026}
      {Tools: Python, PyTorch, OpenCLIP (ViT-B/32), Prototypical Networks, scikit-learn, CUB-200, mini-ImageNet}{https://github.com/SadafZehra/Multimodal_fewshot_prototypes}
      \resumeStarListStart
        \resumeItem{Tested whether adding CLIP class-text embeddings to image prototypes improves 1-shot and 5-shot recognition.}
        \resumeItem{Used standard splits (CUB 100/50/50, mini-ImageNet 64/16/20) and 600 fixed 5-way episodes for all 11 methods.}
        \resumeItem{Built a learned model: adapters refine CLIP features and a gate sets text vs image weight from the shot count.}
        \resumeItem{At 1-shot on CUB, image prototypes scored 81.7\%, text alone (CLIP zero-shot) 95.3\% and both fused 96.1\%.}
        \resumeItem{The learned gate trailed simple fusion (90.3\% vs 96.1\%); whether CLIP saw these classes in pretraining is untested.}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {Glyph Hallucination in Text-to-Image Diffusion: An Error Analysis of Arabic Script Rendering}{2026}
      {Tools: Python, PyTorch, Stable Diffusion 1.5, Hugging Face Diffusers, EasyOCR, Arabic News Corpus (Al Jazeera)}{https://github.com/SadafZehra/Glyph-Hallucination-in-Text-to-Image-Diffusion-An-Error-Analysis-of-Arabic-Script-Rendering}
      \resumeStarListStart
        \resumeItem{Measured how often Stable Diffusion 1.5 writes Arabic words correctly and which script-specific errors it makes.}
        \resumeItem{Kept 177 of 920 Al Jazeera news words that EasyOCR read exactly in clean renders, ruling out OCR errors.}
        \resumeItem{Generated 120 images of 60 test words; scored CER, exact match, no-Arabic rate, dot and letter-form errors.}
        \resumeItem{No word was written correctly (CER 0.95, 95\% CI 0.94 to 0.97), and 18.3\% of images contained no Arabic text.}
        \resumeItem{Medial letters failed most (88\%), isolated least (50\%); 5.6\% of wrong letters differed only by dots.}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {SCACM: Semantic Clustered Attention Conditioning for Few-Shot Generation on Unseen Alphabets}{2026}
      {Tools: Python, PyTorch, Conditional VAE, Attention, IWAE, Omniglot}{https://github.com/SadafZehra/SCACM-Semantic-Clustered-Attention-Conditioning-for-Few-Shot-Generation-on-Unseen-Alphabets}
      \resumeStarListStart
        \resumeItem{Tested whether clustering support images before pooling gives a few-shot CVAE a better condition than averaging.}
        \resumeItem{SCACM groups support embeddings into 3 soft k-means clusters; learned queries attend over clusters and images.}
        \resumeItem{Trained on 964 Omniglot characters (28$\times$28, 1--10 shots); tested vs mean and attention pooling on 659 unseen ones.}
        \resumeItem{Scored likelihood (IWAE NLL), 20-way retrieval (does a sample match its own character?) and sample diversity.}
        \resumeItem{SCACM did not beat averaging (10-shot NLL 105.68 vs 105.58; retrieval 0.29 vs 0.31, real images 0.48).}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {Beyond the Mean Prototype: Multi-Modal Class Representations for Few-Shot Learning}{2026}
      {Tools: Python, PyTorch, Prototypical Networks, Soft k-Means, MAML, Meta-Learning, Omniglot}{https://github.com/SadafZehra/Beyond-the-Mean-Prototype-Multi-Modal-Classes-in-Meta-Learning}
      \resumeStarListStart
        \resumeItem{Replaced the mean prototype of Prototypical Networks with 2 soft k-means centroids per class, for two-style classes.}
        \resumeItem{Made two styles by rotating Omniglot images 90$^\circ$ ($p=0.5$), a synthetic stand-in for real multi-style classes.}
        \resumeItem{Compared with ProtoNet, MAML and pretrain + nearest centroid (5/20-way, 1/5-shot, Conv-4) on 600 paired tasks.}
        \resumeItem{Beat ProtoNet in all four 5-shot settings, CIs excluding zero (best 92.24\% vs 91.77\%, mixed 20-way).}
        \resumeItem{Gains stayed under 0.6 points; 1-shot mostly tied, and my MAML run had a training problem.}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {Few-Label Identification of Mouse Retinal Ganglion Cell Types with Contrastive Learning}{2026}
      {Tools: Python, PyTorch, 1D-CNN, SimCLR-style Contrastive Learning, PCA, scikit-learn, All-GCL}{https://github.com/SadafZehra/Few-Label-Identification-of-Mouse-Retinal-Ganglion-Cell-Types-with-Contrastive-Learning}
      \resumeStarListStart
        \resumeItem{Asked whether label-free contrastive features help identify mouse retinal ganglion cell types with few labels.}
        \resumeItem{Used public calcium-imaging data (All-GCL): 30,888 cells, 69 classifier-labelled types; tested on 2 new experimenters.}
        \resumeItem{Trained a two-branch 1D-CNN with a SimCLR-style loss; compared raw traces, PCA and supervised CNN.}
        \resumeItem{With 1\% labels, contrastive + logistic regression led narrowly (12.7\% vs 11.8\% balanced accuracy, chance 1.4\%).}
        \resumeItem{From 5\% labels supervised CNN won (20.0\% vs 18.4\%); features still showed who recorded the data, like raw traces.}
      \resumeItemListEnd
    \resumeProjectHeadingCode
      {LungCare: Chest X-Ray Lung Damage Assessment System (BS Final Year Project)}{2021}
      {Tools: Python, OpenCV, Flask, React, Firebase}{https://github.com/SadafZehra/MyFYPWebApp}
      \resumeStarListStart
        \resumeItem{Built a web app (React, Flask, Firebase) that takes a chest X-ray and grades lung damage as low or high severity.}
        \resumeItem{Used real X-rays of COVID-19, tuberculosis and pneumonia patients from a hospital.}
        \resumeItem{Masked the lungs with a fixed polygon on 500$\times$500 images and counted pixels per intensity band (OpenCV).}
        \resumeItem{Graded high severity if a brighter band outnumbered dark pixels; a doctor gave this rule and validated 100 images.}
      \resumeItemListEnd
  \resumeSubHeadingListEnd

%-----------SKILLS-----------
\section{Skills}
  \begin{itemize}[leftmargin=0.15in, label={$\circ$}]
    {
    \item{\textbf{Programming \& Frameworks:} Python, PyTorch, TensorFlow/Keras, Hugging Face (Transformers, Diffusers)}
    \item{\textbf{Generative AI:} Conditional VAEs, Adversarial Training (PatchGAN), Perceptual Loss, Stable Diffusion with LoRA}
    \item{\textbf{Computer Vision \& Medical Imaging:} ResNet, U-Net, YOLOv5, OpenCV, CT Segmentation, Fundus, Dermoscopy}
    \item{\textbf{Representation \& Multimodal Learning:} Few-Shot Learning, Prototypical Networks, Contrastive Learning, CLIP}
    \item{\textbf{Vision-Language Models:} Qwen2-VL, In-Context Learning, Hallucination Evaluation (POPE)}
    \item{\textbf{Explainable \& Trustworthy AI:} Grad-CAM, Evidence-Map Models, MC Dropout Uncertainty, Cross-Site Robustness}
    \item{\textbf{Research \& Evaluation:} Ablation Studies, FID, SSIM, Bootstrap Confidence Intervals, Systematic Literature Review}
    }
  \end{itemize}

%-----------VOLUNTEER EXPERIENCE-----------
\section{Volunteer Experience}
  \resumeProjectListStart
    \resumeSubheading
      {Volunteer Teacher, English and Mathematics}{Jun 2023 -- Dec 2023}
      {Home-Based Teaching}{Karachi, Pakistan}
      \resumeStarListStart
        \resumeItem{Taught English and Mathematics \textbf{free of charge} to secondary school (Grade 9) students.}
        \resumeItem{Explained concepts step by step and gave regular practice work to build their understanding.}
        \resumeItem{Developed teaching and mentoring skills by adapting lessons to each student's level.}
      \resumeItemListEnd
    \resumeSubheading
      {Volunteer Instructor, Python Programming}{Jun 2024 -- Aug 2024}
      {Home-Based Teaching}{Karachi, Pakistan}
      \resumeStarListStart
        \resumeItem{Taught an introductory Python programming course \textbf{free of charge} to secondary school (Grade 9) students.}
        \resumeItem{Covered programming basics through hands-on coding exercises.}
      \resumeItemListEnd
  \resumeSubHeadingListEnd

%-----------CERTIFICATIONS-----------
\section{Online Certifications}
  \begin{itemize}[leftmargin=0.15in, label={$\circ$}]
    {
    \item Certified Artificial Intelligence Developer, Presidential Initiative for Artificial Intelligence and Computing (PIAIC), Jan 2023
    \item ServiceNow Certified System Administrator, ServiceNow, Jun 2022
    \item \textbf{Online courses completed:} \href{https://www.edx.org/learn/computer-science/rwth-aachen-university-reinforcement-learning-2}{Reinforcement Learning, RWTH Aachen University (edX)}; \href{https://www.youtube.com/playlist?list=PLoROMvodv4rPOWA-omMM6STXaWW4FvJT8}{Stanford CS236: Deep Generative Models}; \href{https://www.youtube.com/watch?v=dYmJd_fJLW0&list=PLoROMvodv4rMIJ-TvblAIkw28Wxi27B36}{Stanford CS330: Deep Multi-Task and Meta Learning}; \href{https://www.youtube.com/playlist?list=PL5-TkQAfAZFbzxjBHtzdVCWE0Zbhomg7r}{University of Michigan EECS 498-007: Deep Learning for Computer Vision}; \href{https://youtu.be/oXlwWbU8l2o}{OpenCV Course: Full Tutorial with Python (freeCodeCamp)}
    }
  \end{itemize}

%-----------ADDITIONAL-----------
\section{Additional Information}
  {
  \textbf{Languages:} English (Professional; IELTS Academic overall band 6.5, Aug 2026), Urdu (Native) \\
  \textbf{Interests:} Few-shot generative modeling for medical imaging, language-guided and multimodal generation, vision-language models, and explainable and trustworthy AI, especially detecting hallucinated structures in generated images.
  }

%-----------ACHIEVEMENTS-----------
\section{Achievements}
  \begin{itemize}[leftmargin=0.25in, label={$\bullet$}]
    {
    \item Received a \textbf{merit-based scholarship} from NED University of Engineering and Technology for three semesters of the MS in Data Science.
    \item Ranked among the \textbf{top 20 Computer Science students in Karachi} in intermediate (Sir Syed Government Girls College) and received a \textbf{cash prize from the Prime Minister of Pakistan}.
    \item \textbf{Presented a research paper} at the IEEE conference FET'26 (University of Bahrain, online), 22--23 Apr 2026.
    \item Presented my BS final year project at the codeBIT FYP Symposium, University of Karachi, Mar 2022.
    }
  \end{itemize}

\end{document}
