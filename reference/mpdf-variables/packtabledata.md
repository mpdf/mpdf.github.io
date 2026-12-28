---
layout: page
title: packTableData
parent_title: mPDF Variables
permalink: /reference/mpdf-variables/packtabledata.html
modification_time: 2026-12-27T18:59:48+02:00
---

(mPDF &ge; 4.4)

packTableData – Use binary packing of table data to reduce memory usage

# Description

void **packTableData**

Processing tables uses large amounts of internal memory, as the value are stored in an array. Enabling packTableData
causes mPDF to pack the cell borders into a binary form, saving considerable memory. The conversion to and from
binary data slightly increases processing time.

As a guideline, for a table with 12,000 cells on PHP 5.6 to 8.5, peak memory usage was about a third lower and
processing took up to 13% longer.

<div class="alert alert-info" role="alert" markdown="1">
  **Note:** This variable can be changed as any
  <a href="{{ "/configuration/configuration-v7-x.html" | prepend: site.baseurl }}">configuration variable</a>
</div>

# Values

<span class="parameter">$packTableData</span> = `true`\|`false`

**Values**

* `true`: use binary packing of table data
* `false`: does not use binary packing of table data

Default: `false`

# Changelog

<table class="table">
<thead>
<tr>
  <th>Version</th>
  <th>Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td>4.4</td>
  <td>Variable was added.</td>
</tr>
</tbody>
</table>

# See Also

- <a href="{{ "/reference/mpdf-variables/simpletables.html" | prepend: site.baseurl }}">simpleTables</a> - Disables complex table borders etc. to improve performance

