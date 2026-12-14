---
title: 2. Résumé PDF
---

<div class="button-row" style="text-align: center; margin: 2rem 0; display: flex; gap: 1rem; justify-content: center; align-items: center; flex-wrap: wrap;">
  <a href="/static/files/michael_lee_resume.pdf" download class="pdf-embed__btn pdf-embed__btn--primary" style="font-family: 'Calibri', 'DM Sans', Arial, sans-serif; background-color: #7b5ea7 !important; color: #ffffff !important; padding: 0.5rem 1.1rem; border-radius: 4px; font-size: 1.25rem; font-weight: 600; text-decoration: none; display: inline-flex; align-items: center; gap: 0.35rem; white-space: nowrap; line-height: 1.3;">Download Résumé</a>
</div>

<style>
@media (max-width: 600px) {
  .button-row {
    flex-direction: column !important;
    gap: 0.75rem !important;
  }
  .button-row .pdf-embed__btn--primary {
    font-size: 1rem !important;
    padding: 0.4rem 0.85rem !important;
    width: 100%;
    max-width: 300px;
    justify-content: center;
  }
}
</style>

<PdfEmbed 
  src="/static/files/michael_lee_resume.pdf" 
  title="Michael_Lee_Resume.pdf" 
  hideDownload="true"
/>