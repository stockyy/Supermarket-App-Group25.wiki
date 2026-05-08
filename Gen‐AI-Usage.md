# Generative AI Usage & Acknowledgement

## 1. Academic Integrity & Project Rating
As per the Assessment Brief, this project falls under the **Amber** rating for the use of Generative AI. This means our team was permitted to use generative AI tools in a supportive, assistive role throughout the software development lifecycle, particularly with frontend development. 

We have ensured that all AI-generated output was reviewed, tested, and fully understood by the team before integration. The final system and documentation remain a true expression of our own independent academic work.

## 2. How We Utilized Generative AI
In accordance with the permitted uses outlined in the module specification, Group 25 utilized AI models (such as Google Gemini and GitHub Copilot) for the following purposes:

### Data Seeding & Spoof Data
* **Database Population:** We utilized Google Gemini to generate our "Golden JSON" file (`productData.json`). 
* **Rationale:** The specification permits generating spoof data for testing. We found relying on an external API for product data caused CI/CD pipeline instability. Using Gemini to generate a static JSON of 200 realistic products allowed us to create a highly reliable offline testing environment.

### Frontend Development - Warehouse Worker
* **Warehouse Worker**: In development of most of the HTML files (and particularly for the JavaScript that they contain) for the Warehouse Worker, generative AI (Google Gemini) was used, as shown by the code comments.

### Documentation, README Support & Poster Content

- **README and User Guidance:** Generative AI (OpenAI ChatGPT/Codex) was used in a supportive role to help proofread, translate, and structure English-language README guidance for the customer, management, and warehouse workflows. All generated text was reviewed and edited by the team to ensure that it accurately matched the implemented system.

- **Poster Pitch Support:** Generative AI was used to help summarise the Warehouse Manager persona, key system benefits, and poster wording. The final poster content was selected, adapted, and arranged by the team.

- **Image Cropping and Presentation Assets:** Generative AI/Codex assistance was used to help prepare poster-friendly dashboard screenshots by advising on suitable crops and visual placement. The original screenshots came from our implemented application, and the team manually chose which versions to use.

### Testing and Evaluation Support

- **UX Testing Documentation:** Generative AI was used to help draft Markdown-formatted UX testing write-ups, including objectives, scenarios, observation structures, and actionable takeaways. The final content was based on our project context and was edited by the team before being added to the Wiki.

- **Actionable Takeaways:** AI assistance was used to phrase future-work recommendations clearly, but the decisions about what to include were made by the team based on observed usability issues and project time constraints.

### Understanding and Error Identification Support

- **Understanding Existing Code:** Generative AI was used to help explain parts of the existing codebase and clarify how specific frontend pages and user flows were connected. This support was used for understanding only.

- **Bug Identification and Debugging Advice:** Generative AI was used to help identify likely causes of small frontend/user-interface issues and suggest where mistakes may have occurred. Any final changes were reviewed and tested by the team before inclusion.

## 3. Human Review and Responsibility

All AI-assisted outputs were treated as drafts, explanations, or debugging support only. The team remained responsible for checking correctness, editing written content, testing functionality, and ensuring that the final submitted system reflects our own understanding and decision-making.
