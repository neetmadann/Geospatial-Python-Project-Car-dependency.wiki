<h2>📚 GitHub Wiki: Car Dependency Prediction using Urban Form</h2>

<h3>🧭 Overview</h3>
<p>
This project explores the spatial prediction of car dependency in England using socio-demographic, socio-economic, and built environment data—including <strong>urban form</strong> metrics. Machine learning models (Lasso Regression & Random Forest) were applied across 6,791 MSOAs (Middle Super Output Areas) in England.
</p>

<h3>🏙 Introduction</h3>
<p>
Urban design influences mobility patterns. This project studies how <strong>urban morphology</strong>—quantified using geospatial data and <code>momepy</code>—contributes to <strong>car dependency</strong> in England.
</p>
<ul>
  <li>Understand car dependency using traditional factors.</li>
  <li>Assess urban form as a standalone predictor.</li>
  <li>Analyze combined effects of all factors.</li>
</ul>

<h3>❓ Research Questions</h3>
<ul>
  <li><strong>RQ1:</strong> Can socio-demographic, socio-economic, and built environment factors predict car dependency?</li>
  <li><strong>RQ2:</strong> Can urban form alone predict car dependency?</li>
  <li><strong>RQ3:</strong> When controlling for traditional factors, do urban form metrics significantly improve predictive accuracy?</li>
</ul>

<h3>📊 Data Sources</h3>
<ul>
  <li><strong>Car Ownership:</strong> Department for Transport (DFT) – LSOA level – Car license registrations</li>
  <li><strong>Socio-Demographic & Economic:</strong> Office for National Statistics – LSOA level – Age, education, income, household composition</li>
  <li><strong>Urban Form:</strong> OpenStreetMap + momepy – MSOA level – 68 metrics for buildings, plots, and streets</li>
  <li><strong>Accessibility:</strong> National Audit Office (NAO) – LSOA level – Journey times to services via public transport</li>
</ul>

<h3>⚙️ Feature Engineering</h3>
<ul>
  <li><strong>Dependent Variable:</strong> Car by population (<code>car_by_pop</code>)</li>
  <li><strong>Independent Variables:</strong></li>
  <ul>
    <li>27 traditional features (e.g., age, income, education, accessibility)</li>
    <li>68 urban form metrics (e.g., building elongation, street openness)</li>
  </ul>
  <li>All features standardized and aggregated to MSOA level.</li>
</ul>

<h3>🤖 Modeling</h3>
<ul>
  <li><strong>Techniques:</strong> Lasso Regression (interpretable, handles multicollinearity) & Random Forest (non-linear modeling)</li>
  <li><strong>Validation:</strong> Spatial K-Fold Cross Validation (K=4) using K-Means clustering</li>
  <li><strong>Evaluation Metric:</strong> R² Score</li>
</ul>

<h3>📈 Results</h3>
<table>
  <thead>
    <tr>
      <th>Model</th>
      <th>Lasso R²</th>
      <th>Random Forest R²</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Model 1 (Traditional only)</td>
      <td>0.80</td>
      <td>0.783</td>
    </tr>
    <tr>
      <td>Model 2 (Urban Form only)</td>
      <td>0.71</td>
      <td>0.76</td>
    </tr>
    <tr>
      <td>Model 3 (All Features)</td>
      <td>0.81</td>
      <td>0.80</td>
    </tr>
  </tbody>
</table>

<ul>
  <li>Urban form <strong>alone</strong> explains ~70% of car dependency variance.</li>
  <li>Urban form <strong>adds ~1%</strong> predictive power when combined with other features.</li>
  <li><strong>London</strong> was consistently the most difficult region to predict accurately.</li>
</ul>

<h3>🏗 Urban Form Insights</h3>
<p>Top urban form predictors:</p>
<ul>
  <li><strong>Cell Alignment (stbCeA):</strong> High misalignment = higher car dependency</li>
  <li><strong>Street Openness (sdsSPO):</strong> More open streets = lower walkability → higher car usage</li>
  <li><strong>Street Height Profile (sdsSPH):</strong> Lower street profile = suburban/rural typology → more car reliance</li>
</ul>

<p>Urban form reflects architectural styles:</p>
<ul>
  <li><strong>Modernist/Suburban:</strong> Higher car dependency</li>
  <li><strong>Compact/Traditional/Urban:</strong> Lower car dependency</li>
</ul>

<h3>✅ Conclusion</h3>
<ul>
  <li>Urban form is a <strong>powerful predictor</strong> of car dependency.</li>
  <li>It provides <strong>additional predictive value</strong> beyond traditional socio-economic data.</li>
  <li>Urban planning using <strong>morphometrics</strong> can inform sustainable transport policy.</li>
</ul>

<h3>🚀 Future Work</h3>
<ul>
  <li>Expand to <strong>temporal models</strong> (longitudinal prediction).</li>
  <li>Incorporate <strong>neural networks</strong> or <strong>ensemble models</strong> while preserving interpretability.</li>
  <li>Extend to <strong>other UK regions</strong> and integrate <strong>vehicle type analysis</strong>.</li>
  <li>Study <strong>causality</strong> in urban form vs. car usage.</li>
</ul>
