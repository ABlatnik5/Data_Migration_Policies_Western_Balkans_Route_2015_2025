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

<b>Variables</b>: Contains the additional country-level variables used to examine the broader context in which migration policies developed. These variables are used in conjunction with the policy-rating data to explore the relationship between migration policy development and relevant political, social, economic, institutional, and migration-related conditions. The indexes that were examined are as follows::
<ul>
  <li>Human Freedom Index (source: https://www.fraserinstitute.org/studies/human-freedom-index-2024)</li>
  <li>Civil Society Participation Index (source: https://www.theglobaleconomy.com/rankings/civil_society_participation_index/)</li>
  <li>Political Stability Index (source: https://databank.worldbank.org/SAARC-Country-Political-Stability-Index/id/6282cd19)</li>
  <li>Academic Freedom Index (source: https://www.theglobaleconomy.com/rankings/academic_freedom_index/)</li>
  <li>Economic Freedom Index (source: https://www.heritage.org/index/pages/all-country-scores)</li>
  <li>Democracy Index (source: https://ourworldindata.org/grapher/democracy-index-eiu)</li>
  <li>Electoral Democracy Index (source: https://ourworldindata.org/grapher/democracy-index-eiu)</li>
  <li>Liberal Democracy Index (source: https://ourworldindata.org/grapher/democracy-index-eiu)</li>
  <li>RSF Press Freedom Index (source: https://rsf.org/en/index?year=2025)</li>
</ul>

<b>Variables_Graphs</b>: Contains a table for each country with normalized index values. The indexes used for comparison are the Human Freedom Index, Civil Society Participation Index, Political Stability Index, Academic Freedom Index, Economic Freedom Index, and Liberal Democracy Index. The worksheet also contains graphs showing the selected indexes alongside the policy rating over the period from 2015 to 2025. These graphs are intended to facilitate comparisons between the examined indexes and the policy rating over time for each country.

<h2>ABOUT MIG@B PROJECT</h2>
Political developments in the European Union since 2015 have been marked by the refugee or migration crisis. A defining characteristic of migration flows into the EU since 2015 has been their unpredictability. With the emergence of the so-called Balkan Route and the arrival of larger numbers of migrants, the countries between Greece and Austria were the first to encounter these flows, and they were prepared to varying degrees. Since mid-2015, the countries along the Balkan Route have frequently changed their approaches and measures, as well as amended regulations and legislation governing the treatment of migrants. The uncoordinated and inadequate responses of individual countries and EU institutions have led to situations in which public safety, as well as the health of migrants and local populations, has been or continues to be at risk. Insufficient and delayed communication with the public has contributed to growing dissatisfaction among parts of the population regarding the arrival of migrants, an increase in hate speech, and greater support for far-right political parties and movements. <br/><br/>

Modelling the dynamics of migration flows in the EU and its surrounding region in a way that enables an understanding of the processes underlying the emergence of new migration routes, potential humanitarian crises, and other unforeseen phenomena requires a broad approach. This approach should integrate all relevant factors influencing route selection, as well as multiple modelling methods capable of representing migration flows.

The aim of the research is to develop a model that will enable researchers and stakeholders involved in migration management to understand the processes underlying migration flows and to identify potential new phenomena in migration dynamics, as well as new theories of migration relevant to understanding the current refugee or migration crisis in the EU.

Research has made it possible to identify several rules that influence individuals' decisions regarding migration and the selection of destination countries. Based on these rules, the history of changes in migration policies and measures implemented by countries along migration routes, and the economic and political conditions in countries of origin and destination, an innovative and original model will be developed to simulate migration flows in the EU and its surrounding region and to anticipate the effects of potential measures and policy changes in the field of migration.

The model will take into account the influence of conditions in countries of origin, transit, and destination; the influence of geographical and political borders; and the influence of migration and asylum policies on the formation of migration routes and migration flows.

The developed model will facilitate an understanding of the dynamics of migration flows and, within the social sciences, enable the development of new theories. It will also represent a good practice in the integration of different modelling methods, thereby encouraging the development of multi-method simulation models in other problem domains.
The originality and innovativeness of the proposed simulation model stem from the integration of multiple modelling methodologies. This enables fine-grained modelling of migration processes within a real-world geopolitical environment, as well as the modelling of emergent phenomena using an agent-based methodology. This facilitates an understanding of migration dynamics under turbulent geopolitical conditions and enables the anticipation of relevant new phenomena and regularities in migration flows.

The simulation model represents a new and original contribution to science in the social sciences, both in the field of migration-flow research and in the fields of information studies, logistics, and cybernetics, as well as systems modelling and simulation.

The migration crisis in the EU and the inadequate response of the EU and its Member States have contributed to a decline in political stability within the EU. Consequently, the study of migration flows and the development of models to support decision-making in migration management and the treatment of migrants constitute a relevant field of research, with research in this area having a significant potential impact.

The results of the research will be important for the social sciences in the study of migration, as well as for institutions and organisations that will be able to use our model as a decision-support tool in different scenarios of future developments and in the preparation of strategies, policies, and measures for managing migration flows under changing geopolitical conditions.

We intend to continue our work in this field by expanding the consortium and participating in national and EU-level funding calls.

SICRIS (Slovenian Current Research Information System) page of the MIG@B Project: https://cris.cobiss.net/ecris/si/en/project/20033

<h2>ACKNOWLEDGEMENTS</h2>
The work was supported by the Slovenian Research and Innovation Agency [Research program No. P1-0383, Complex networks and research projects J5-4585: “MIG@B, Modelling of international migrant flows in the Balkans” and J7-3156: “Synergistic Integration of Quantitative Sociology and STEM fields to resolve Critical Social Dilemma: the Cases of Vaccination, Migration, and Corruption”].
