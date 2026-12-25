---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p>
  <a class="btn btn--primary" href="{{ base_path }}/files/cv_Hee-Sung_Kim.pdf" download>Download CV (PDF)</a>
  <a class="btn btn--inverse" href="{{ base_path }}/files/cv_Hee-Sung_Kim.pdf" target="_blank" rel="noopener">Open in new tab</a>
</p>

<iframe id="cv-preview" hidden data-src="{{ base_path }}/files/cv_Hee-Sung_Kim.pdf#navpanes=0&view=FitH" title="CV of Hee-Sung Kim" style="width:100%; height:85vh; min-height:700px; border:1px solid #ddd;"></iframe>

<script>
  // Inline PDF preview is unreliable on phones, so show it only on larger screens with a PDF viewer.
  (function () {
    if (navigator.pdfViewerEnabled === false || window.matchMedia("(max-width: 768px)").matches) return;
    var frame = document.getElementById("cv-preview");
    frame.src = frame.getAttribute("data-src");
    frame.hidden = false;
  })();
</script>
