<h2>ABOUT THE DATASET</h2>

The dataset (Policies_Final.xlsx) contains the complete database of migration-related policies and key policy events used in the analysis presented in the article "A Multidimensional Framework for Evaluation of Migration Policies: Case of Post-Migration Crisis Policy Evolution in Countries on the Western Balkans Route". The dataset comprises 146 policies and key events adopted between 2015 and 2025 across nine countries on the Western Balkans migration route.

The file contains multiple worksheets: Sources, Croatia_Policies, Croatia_Rating, Bosnia_and_Herzegovina_Policies, Bosnia_and_Herzegovina_Rating, Serbia_Policies, Serbia_Rating, North_Macedonia_Policies, North_Macedonia_Rating, Montenegro_Policies, Montenegro_Rating, Albania_Policies, Albania_Rating, Kosovo_Policies, Kosovo_Rating, Slovenia_Policies, Slovenia_Rating, Hungary_Policies, Hungary_Rating, Western_Balkan_Rating, Western_Balkan_Tables, Variables, Variables_Graphs.

<b>Sources:</b> The table presents the primary sources used to compile the migration policy dataset. Official government websites, international organizations, and reputable media outlets were used to identify and verify migration-related policies. The table reports the number of policy records for which each source served as the primary reference.

<b>[Country]_Policies:</b> The tables within these worksheets (Croatia_Policies, Bosnia_and_Herzegovina_Policies, Serbia_Policies, North_Macedonia_Policies, Montenegro_Policies, Albania_Policies, Kosovo_Policies, Slovenia_Policies and Hungary_Policies) consist of the following columns:
<ul>
  <li><b>Country ID:</b> <i>The ID of the country. The identifier is retained from the AnyLogic migration simulation model developed as part of the MIG@B Project, ensuring consistency between the policy dataset and the simulation model. The data contained in this dataset will also be used to inform and parameterize the AnyLogic simulation model of migration flows along the Western Balkans route.</i></li>
  <li><b>Country:</b> <i>The country’s official name.</i></li>
  <li><b>Date:</b> <i>The date on which the policy, decision, or event took place. If multiple sources provide different dates, the official date is used (from government sites); if no official date is available, the most frequently reported date is used.</i></li>
  <li><b>Policy / Decision / Event:</b> <i>The title of the policy, decision, or event. The title used in the primary source is retained. Where deemed necessary, we modified the title to make it more descriptive or concise.</i></li>
  <li><b>Category:</b> <i>Classifies the policy according to one of the four policy categories used in the framework: Legislative Framework, Border Control, International Cooperation, or Crisis Response.</i></li>
  <li><b>Calculated Rating:</b> <i>The overall calculated policy rating derived from the scores assigned across the four impact dimensions. It represents the aggregated evaluation of the policy within the proposed multidimensional framework.</i></li>
  <li><b>Rating:</b> <i>The original overall policy rating assigned to the policy before the dimensional weighting/calculation is applied.</i></li>
  <li><b>Impact on Country:</b> <i>Assesses the policy's effect on the country in which the policy was implemented, using a scale [-1, 1].</i></li>
  <li><b>Impact on Other Countries:</b> <i>Assesses the policy's effects on neighbouring or other countries affected by the policy, using a scale [-1, 1].</i></li>
  <li><b>Impact on Migrants:</b> <i>Assesses the policy's effect on migrants, asylum seekers, refugees, or other relevant migrant groups, using a scale [-1, 1].</i></li>
  <li><b>Impact on EU Relations:</b> <i>Assesses the policy's implications for the country's relationship with the European Union and EU migration governance, using a scale [-1, 1].</i></li>
  <li><b>Impact Value:</b> <i>Numerical representation of the overall impact classification, used to quantify the qualitative impact assessment. In the framework, Low = 0.33, Medium = 0.66, and High = 1.00.</i></li>
  <li><b>Impact:</b> <i>Categorizes the overall magnitude of the policy's impact as Low, Medium, or High, based on the calculated Impact Value.</i></li>
  <li><b>Impact Reasoning:</b> <i>Provides a qualitative justification for the assigned impact scores.</i></li>
  <li><b>Source Name:</b> <i>Identifies the organization, institution, publication, or other source from which the policy information was obtained or verified.</i></li>
  <li><b>Main Source Link:</b> <i>Provides the URL of the principal source used to document the policy or event.</i></li>
  <li><b>Total Records Analysed:</b> <i>Indicates the total number of source records or documentary records reviewed for the respective policy/event during the analysis.</i></li>
</ul>

<b>[Country]_Rating:</b> These worksheets (Croatia_Rating, Bosnia_and_Herzegovina_Rating, Serbia_Rating, North_Macedonia_Rating, Montenegro_Rating, Albania_Rating, Kosovo_Rating, Slovenia_Rating and Hungary_Rating) consists of the following elements:
<ul>
  <li><b>Rating Table:</b> This table presents the annual and cumulative evolution of the migration policy rating for the respective country over the 2015–2025 period.</li>
  <ul>
    <li><b>Year:</b> <i>The year for which the annual policy rating is calculated.</i></li>
    <li><b>Rating Change:</b> <i>The net change in the country's policy rating during the respective year, calculated by aggregating the ratings of all policies/events recorded for that year. Positive values indicate an overall increase, while negative values indicate an overall decrease in the policy rating.</i></li>
    <li><b>Rating Value:</b> <i>The cumulative policy rating for the country at the end of the respective year. It is obtained by adding the annual Rating Change to the previous year's Rating Value, thereby representing the evolution of the overall policy position over time.</i></li>
  </ul>
  <li><b>Policy rating graph:</b> Shows Rating Value per Year.</li>
  <li><b>Rating PivotTable:</b> Used to support the primary Rating Table.</li>
</ul>

<b>Western_Balkan_Rating:</b> All policies, decisions, and events consolidated into a single table. (table: Western_Balkans_Policies).

<b>Western_Balkan_Tables</b>: The worksheet contains aggregated tables derived from the consolidated policy database. These tables support the comparative analysis of migration policy evolution across the countries included in the study and provide the underlying calculations for regional-level comparisons and visualizations presented in the article.

<b>Variables</b>: Contains the additional country-level variables used to examine the broader context in which migration policies developed. These variables are used in conjunction with the policy-rating data to explore the relationship between migration policy development and relevant political, social, economic, institutional, and migration-related conditions.

<b>Variables_Graphs</b>: WIP

<h2>ABOUT MIG@B PROJECT</h2>
You can find more information about the MIG@B Project here: https://dk.um.si/Dokument.php?id=199813&lang=eng

<h2>ACKNOWLEDGEMENTS</h2>
The work was supported by the Slovenian Research and Innovation Agency [Research program No. P1-0383, Complex networks and research projects J5-4585: “MIG@B, Modelling of international migrant flows in the Balkans” and J7-3156: “Synergistic Integration of Quantitative Sociology and STEM fields to resolve Critical Social Dilemma: the Cases of Vaccination, Migration, and Corruption”].
