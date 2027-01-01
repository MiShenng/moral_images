# Seeing Morality in Images

> **Seeing Morality in Images: Visual Relationships and the Moral Reframing of Authentic Images in Cheapfakes**
>
> **Status: Work in Progress**
>
> This project is my undergraduate thesis and the research project I am most excited about so far!

## Study Overview

How do images convey moral meaning? How can the same photograph support different moral interpretations when accompanied by misleading textual claims?

Drawing on Schema Theory and Moral Foundations Theory (MFT), this project investigates how moral meaning is constructed through visual information and subsequently reframed in the circulation of visual misinformation. It focuses on cheapfakes in which authentic photographs are repurposed through misleading captions.

The project consists of two complementary studies. The first examines the relationship between visual representation and human moral judgments. The second investigates how misleading captions reinterpret the relationships depicted in authentic photographs by altering contextual information about identities, intentions, and responsibilities.

## Research Questions

- **RQ1:** How are observable visual features associated with overall moral evaluations of images?
- **RQ2:** After accounting for individual visual elements and their co-occurrence, do relationships among depicted entities, states, and actions explain additional variation in overall moral evaluations and in how strongly images evoke each moral foundation?
- **RQ3:** How do misleading captions reconstruct the moral meaning of authentic images by redefining the identities, intentions, and responsibilities of the parties involved?

## Data and Methods

### Study 1. Visual Relationships and Moral Evaluation

Study 1 draws on images and human ratings from the Socio-Moral Image Database (SMID). The unit of analysis is the individual image.

**Visual Feature Analysis (RQ1)**

I used computer vision to extract features related to color, brightness and contrast, visual complexity, and the visibility and prominence of people and faces. I then used multiple linear regression to examine how these features relate to each image’s mean moral rating.

**Coding Visual Relationships (RQ2)**

I developed a coding scheme for entities, states, actions, and the relationships among them. I use vision-language models (VLMs) to apply these rules and record the results in a structured format.

**Regression Model Comparisons (RQ2)**

I will fit a series of nested multiple linear regression models for each of six outcomes. The first is the overall moral rating of an image. The other five capture how strongly the image evokes care, fairness, ingroup loyalty, authority, and purity, respectively. I will examine which visual elements are most strongly associated with each rating and how much additional variation the relationships among them explain.

### Study 2. Moral Reframing in Visual Misinformation

**Paired Dataset Construction (RQ3)**

Drawing on public records from fact-checking organizations, I have begun assembling two captions for each authentic photograph. One preserves the misleading claim as it circulated. The other is a factual description I write in the same language based on verified evidence.

**Paired Content Analysis (RQ3)**

I will first examine each photograph on its own, recording the relationships visible in the image and the roles that remain unclear. I will then pair the photograph with each caption and compare how the two versions describe who is affected, what motivates those involved, and who bears responsibility.

The analysis will also include cases in which factual details change while attributions of responsibility remain the same. This study does not directly measure how audiences’ moral judgments change in response to different captions.

## Expected Contributions

1. **Connecting visual representation with moral evaluation.** Examine how observable visual features are associated with human moral judgments.
2. **Developing a relational account of visual moral schemas.** Investigate how relationships among entities, states, and actions convey morally relevant information in images with and without visible people.
3. **Explaining moral reframing in cheapfakes.** Identify how misleading captions use ambiguities in authentic photographs to redirect attributions of responsibility.
4. **Connecting moral psychology and multimodal misinformation research.** Develop a framework for understanding how images and text jointly construct moral meaning in misinformation.

## Repository Note

This repository currently contains preliminary research notes. I will organize and share the research design, analytical procedures, and supporting materials as the project progresses.
