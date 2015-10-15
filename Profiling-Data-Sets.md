<div id="table-wrapper" style="position:relative">
  <div id="table-scroll" style="overflow:auto">
<table width="954" cellpadding="4" cellspacing="0" style="page-break-before: always"><colgroup><col width="315"> <col width="310"> <col width="303"></colgroup>

<tbody>

<tr>

<td colspan="3" width="944" height="27" valign="top" style="border: 1px solid #000000; padding: 0.04in">

<font size="2" style="font-size: 10pt">**Profiling Data Sets**</font>

</td>

</tr>

<tr valign="top">

<td width="315" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">

<font size="2" style="font-size: 10pt">**Quality**</font>

<font size="2" style="font-size: 10pt">**- does the data correctly represent the real-world construct to which it refers?**</font>

<table width="100%" cellpadding="4" cellspacing="0"><colgroup><col width="256*"></colgroup>

<tbody>

<tr>

<td width="100%" valign="top" style="border: 1px solid #000000; padding: 0.04in">

<font size="2" style="font-size: 10pt"><u>Completeness</u> – percentage of elements properly populated</font>

<font size="2" style="font-size: 10pt">e.g. testing for NULLs and empty strings where not appropriate</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Validity</u> – percentage of elements whose attributes possess meaningful values</font>

<font size="2" style="font-size: 10pt">e.g. a comparison constraint like {male; female}</font>

<font size="2" style="font-size: 10pt">or an interval constraint like age = [0,110]</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Consistency</u> – a measure of the degree to which two or more data attributes satisfy a well-defined dependency constraint</font>

<font size="2" style="font-size: 10pt">e.g. zip-code – state consistency</font>

<font size="2" style="font-size: 10pt">gender – pregnancy consistency</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Uniqueness</u> – the number of unique values taken by an attribute, or a combination of attributes in a dataset</font>

<font size="2" style="font-size: 10pt">e.g. frequency distribution of an element</font>

<font size="2" style="font-size: 10pt">note. The more homogeneous the data values of an element, the less useful the element is for analysis purposes.</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Duplication</u> – a measure of the degree of replication of distinct observations per observation unit type</font>

<font size="2" style="font-size: 10pt">e.g. greater than 1 registration per student per official reporting period</font>

<font size="2" style="font-size: 10pt">note. Duplication can occur as a result of choice of level of aggregation; for example, aggregating to a single student registration per academic year when registration information is actually collected multiple times per academic year.</font>

</td>

</tr>

</tbody>

</table>

</td>

<td width="310" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: none; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0in">

<font size="2" style="font-size: 10pt">**Structure**</font>

<font size="2" style="font-size: 10pt">**- is the data appropriately structured for purposes of analysis?**</font>

<table width="100%" cellpadding="4" cellspacing="0"><colgroup><col width="256*"></colgroup>

<tbody>

<tr>

<td width="100%" valign="top" style="border: 1px solid #000000; padding: 0.04in">

<font size="2" style="font-size: 10pt"><u>Missing Variables</u> – values in column headers instead of variable names</font>

<font size="2" style="font-size: 10pt">e.g. value-ranges being used as column headers (0-9|10-19|20-29|…)</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Combined Variables</u> – more than one variable represented in a attribute (column) value</font>

<font size="2" style="font-size: 10pt">e.g. an attribute combining gender and age (m25, f32,...)</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Multiple Observation Directions</u> – variables in both columns and rows</font>

<font size="2" style="font-size: 10pt">e.g. a dataset with an element(column) for each day of the month (horizontal) and an element(column) for 'month' (vertical)</font>

<font size="2" style="font-size: 10pt">note. the messiest and can be dealt with multiple ways according to the needs of the specific analysis</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Combined Observation Unit Types</u> – more than one observation unit type per table</font>

<font size="2" style="font-size: 10pt">e.g. a table containing both individual demographic data and a periodic measurement like weekly attendance – demographic data and weekly attendance are separate observational units and need to be in separate datasets.</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Divided Observation Unit Type</u> – an observation unit type is split among multiple tables</font>

<font size="2" style="font-size: 10pt">e.g. individual demographic information split among several datasets; for example, separate tables for gender, ethnicity, and surname.</font>

</td>

</tr>

</tbody>

</table>

</td>

<td width="303" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt">**Metadata**</font>

<font size="2" style="font-size: 10pt">**- are datasets (tables) observation units (rows) and their attributes (columns) consistently named, sufficiently described, and appropriately formatted for combination with other datasets?**</font>

<table width="100%" cellpadding="4" cellspacing="0"><colgroup><col width="256*"></colgroup>

<tbody>

<tr>

<td width="100%" valign="top" style="border: 1px solid #000000; padding: 0.04in">

<font size="2" style="font-size: 10pt"><u>Observation Unit Definition</u> – Datasets (tables) without definition and/or non-meaningful/confusing naming</font>

<font size="2" style="font-size: 10pt">note. Many times it is necessary to first generate a dataset that represents only a single observational unit type before creating a definition</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Observation Unit Attributes Definition</u> - Attributes (columns) without definition and/or non-meaningful/confusing naming</font>

<font size="2" style="font-size: 10pt">note. It is sometimes necessary to separate multiple variables represented in a single attribute (column) before creating definitions</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Semantic Confusion</u> <span style="text-decoration: none">-</span> <span style="text-decoration: none">Attributes with</span> <span style="text-decoration: none">the s</span><span style="text-decoration: none">ame</span> <span style="text-decoration: none">n</span><span style="text-decoration: none">ame but</span> <span style="text-decoration: none">d</span><span style="text-decoration: none">ifferent</span> <span style="text-decoration: none">d</span><span style="text-decoration: none">efinition</span><span style="text-decoration: none">s</span></font>

<font size="2" style="font-size: 10pt">e.g. an attribute named “Grade” can refer to both a 'score' for a test/class or the 'level/year' of schooling</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Multiple Attribute Names</u> - Attributes with different names but the same definition</font>

<font size="2" style="font-size: 10pt">e.g. attributes name “Grade” and “Year” both referring to 'level/year' of schooling</font>

</td>

</tr>

<tr>

<td width="100%" valign="top" style="border-top: none; border-bottom: 1px solid #000000; border-left: 1px solid #000000; border-right: 1px solid #000000; padding-top: 0in; padding-bottom: 0.04in; padding-left: 0.04in; padding-right: 0.04in">

<font size="2" style="font-size: 10pt"><u>Inconsistent Attribute Formats</u> – Attributes of the same type that are formatted differently</font>

<font size="2" style="font-size: 10pt">e.g. most commonly an issue when dealing with dates and times</font>

</td>

</tr>

</tbody>

</table>

</td>

</tr>

</tbody>

</table>
</div>
</div>

<font size="2" style="font-size: 11pt">Following profiling, the next issues to be addressed are issues of ontology selection/creation and dataset linkage.</font>