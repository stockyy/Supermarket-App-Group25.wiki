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