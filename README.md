# Assessment of the Potential of Emerging Large Language Models for Structural Analysis

## Overview

<p align="justify">
This framework is designed to assess the capabilities of emerging Large Language Models (LLMs), such as GPT-4, in performing structural analysis of beams. The goal is to determine the accuracy and robustness of  LLMs in structural analysis of beams in an agent based framework and their  ability to make sense of results to generate quality(fit for purpose) structural analysis reports.
</p>

![User Interface](resources/ui_small.jpg)

## Framework Components

<p align="justify">
The framework consists of 7 major components: a User Interface; Task Packager; Model Interface; Utility Tools; Response Retriever; Instruction Runner and a PDF Generator.  
</p>

![Visualization of Framework](resources/Framework.jpg)

<p align="justify">
The <b>User Interface</b> provides an input area, where the user can enter the beam analysis task. It also provides an area where the generated output will be displayed, a drop-down button to enable the user select which Large Language Model they want to solve the task and an option to interchange between themes.
</p>

<p align="justify">
The <b>Task Packager</b> retrieves the task from the input area, and aggregates it with the system prompt. The system prompt is a sequence of characters that inform the LLM of its role. In this case the system prompt informs the LLM that it's a structural analysis engineer. The Task packager also removes unnecessary character sequences such as redundant spaces, new line characters to minimize tokens so as to reduce costs.
</p>

<p align="justify">
The <b>Model Interface</b> is an abstraction that provides two functions: one to send the task to the LLM and the other to receive the response from the LLM. We take advantage of the abstraction principle of object-oriented programming by having two separate classes that implement the Model Interface. This is to ensure LLM agonism of the framework. This means the framework can support other LLMs apart from GPT e, for example to support Gemini, all we would have to do is to have a class that implements the model interface abstract class using Gemini API. The model interface has access to Utility Tools such as unit convertor and a materials database.
</p>

<p align="justify">
The <b>Response Retriever</b> gets the response of the LLM and parses it to retrieve either the instructions that solve the task or the report details. The <b>Instruction Runner</b> executes the task solution, while the PDF Generator uses the report details to generate a printable report as specified by the LLM.
</p>

<p align="justify">
Labels A, B, C, D, E, F, G in figure above represent the events that lead to calling of a given component of the framework. Event A occurs when the user clicks the send button of the User Interface after entering a task in the input area. Event E, occurs when the Instruction Runner has completed execution of the LLM solution to the task. It then delivers the solution (support reactions, shear and bending moment along the beam length) to the Task Packager.
</p>

<p align="justify">
Event B; submission of the task to the Model Interface occurs after either event A or E. The nature of the task submitted depends on which of the events A or E has occurred. If event A has occurred, the task submitted requests the structural engineer (LLM) to generate instructions that solve the task, otherwise the request is to write the structural analysis report.
</p>

<p align="justify">
Event C occurs after the Model Interface (Structural Engineer) has generated a response. Depending on the task, the response can be a task solution instruction leading to triggering of event D, or structural analysis report details, triggering event F. The structural analysis details are expected in html format. Event G is triggered after the PDF Generator has parsed the html report. This event causes a printable report to be displayed in the report display area of the user interface.
</p>
  
## Sample Outputs

<p align="justify">
The framework was run on three beam problems covering different materials, support conditions and load types. For each task the LLM wrote the analysis instructions, the Instruction Runner computed the reactions, shear forces and bending moments, and the LLM turned those results into the HTML report below, which the PDF Generator made printable. Each report contains an executive summary, the beam configuration with a loading schematic, support reactions, shear force and bending moment diagrams with tables of critical values, engineering recommendations and a conclusion.
</p>

| # | Report | Beam | Loading | Key results |
|---|--------|------|---------|-------------|
| 1 | Two-Span Continuous Steel Beam | Steel, 200 × 400 mm, 16 m (7 m + 9 m), fixed–roller–fixed | 20 kN point load 4 m from the left end; 10 kN/m UDL on the 9 m span | Max moment 77.98 kN·m and max shear 48.49 kN at the right support; middle support reaction 59.41 kN |
| 2 | Simply Supported Timber Beam | Timber, 225 × 225 mm, 6 m, pin–roller | 9 kN/m UDL over the full span plus a 16 kN point load at midspan | Reactions 35.0 kN at each support; max moment 64.5 kN·m at midspan |
| 3 | Cantilever Reinforced Concrete Beam | Reinforced concrete, 300 × 300 mm, 6 m, fixed at one end | Triangular load from 0 at the free end to 25 kN/m at the fixed end | Max shear 75 kN and max (negative) moment 150 kN·m at the fixed end |

### 1. Two-Span Continuous Steel Beam

<p align="center">
<img src="resources/page-01.png" alt="Steel beam report, page 1" width="32%">
<img src="resources/page-03.png" alt="Steel beam report, support reactions" width="32%">
<img src="resources/page-05.png" alt="Steel beam report, bending moment" width="32%">
</p>

<details>
<summary>Show all pages of the steel beam report (pages 1–8)</summary>
<p align="center">
<img src="resources/page-01.png" alt="Page 1" width="32%">
<img src="resources/page-02.png" alt="Page 2" width="32%">
<img src="resources/page-03.png" alt="Page 3" width="32%">
<img src="resources/page-04.png" alt="Page 4" width="32%">
<img src="resources/page-05.png" alt="Page 5" width="32%">
<img src="resources/page-06.png" alt="Page 6" width="32%">
<img src="resources/page-07.png" alt="Page 7" width="32%">
<img src="resources/page-08.png" alt="Page 8" width="32%">
</p>
</details>

### 2. Simply Supported Timber Beam

<p align="center">
<img src="resources/page-09.png" alt="Timber beam report, page 1" width="32%">
<img src="resources/page-12.png" alt="Timber beam report, shear force" width="32%">
<img src="resources/page-13.png" alt="Timber beam report, bending moment" width="32%">
</p>

<details>
<summary>Show all pages of the timber beam report (pages 9–15)</summary>
<p align="center">
<img src="resources/page-09.png" alt="Page 9" width="32%">
<img src="resources/page-10.png" alt="Page 10" width="32%">
<img src="resources/page-11.png" alt="Page 11" width="32%">
<img src="resources/page-12.png" alt="Page 12" width="32%">
<img src="resources/page-13.png" alt="Page 13" width="32%">
<img src="resources/page-14.png" alt="Page 14" width="32%">
<img src="resources/page-15.png" alt="Page 15" width="32%">
</p>
</details>

### 3. Cantilever Reinforced Concrete Beam

<p align="center">
<img src="resources/page-16.png" alt="Cantilever beam report, page 1" width="32%">
<img src="resources/page-19.png" alt="Cantilever beam report, shear force" width="32%">
<img src="resources/page-20.png" alt="Cantilever beam report, bending moment" width="32%">
</p>

<details>
<summary>Show all pages of the cantilever beam report (pages 16–24)</summary>
<p align="center">
<img src="resources/page-16.png" alt="Page 16" width="32%">
<img src="resources/page-17.png" alt="Page 17" width="32%">
<img src="resources/page-18.png" alt="Page 18" width="32%">
<img src="resources/page-19.png" alt="Page 19" width="32%">
<img src="resources/page-20.png" alt="Page 20" width="32%">
<img src="resources/page-21.png" alt="Page 21" width="32%">
<img src="resources/page-22.png" alt="Page 22" width="32%">
<img src="resources/page-23.png" alt="Page 23" width="32%">
<img src="resources/page-24.png" alt="Page 24" width="32%">
</p>
</details>

## Credits

<p align="justify">
Some classes in the utility interface leverage functionality from <b>IndeterminateBeam</b> by Jesse Bonanno. You can access it at:  
</p>

[👉 IndeterminateBeam GitHub Repository](https://github.com/JesseBonanno/IndeterminateBeam)

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.
