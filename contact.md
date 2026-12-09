---
layout: page
hero_label: "Contact ComputerWorks.AI"
page_title: Talk Directly With a Senior Engineer in Ukiah
title: Talk Directly With a Senior Engineer in Ukiah
permalink: /contact/
published: true
---

<p>No Tier-1 call screener and no out-of-county dispatch queue. Call <a class="phone-cta" href="tel:+17073918275">(707) 391-8275</a> or send a note below. On-site support is available across Mendocino and Lake counties by arrangement.</p>
<section class="cwai-content" id="urgent" aria-labelledby="contact-triage">
  <h2 id="contact-triage">How Can We Help?</h2>
  <p>Select what fits best to see what to include in the form below.</p>
  <label class="cwai-select-label" for="service-select">Service Needed</label>
  <select id="service-select" name="service" class="cwai-select">
    <option value="">Choose a service...</option>
    <option value="urgent">Urgent Server, Network, or Workstation Help (No contract required)</option>
    <option value="managed">Ongoing Managed IT &amp; Infrastructure Ownership</option>
    <option value="compliance">Cyber Insurance or HIPAA Technical Readiness</option>
    <option value="automation">Practical AI, Workflow Automation, or SaaS Subscription Replacement</option>
    <option value="rescue">$399 48-Hour Website Rescue / Static Site Modernization</option>
  </select>
  <div id="service-guidance" class="cwai-triage-note" aria-live="polite">
    Include the service you need, what changed, and any deadline in your message below.
  </div>
</section>
<script>
(function () {
  var messages = {
    urgent: '<strong>Urgent Help:</strong> For active outages, call <a href="tel:+17073918275">(707) 391-8275</a> directly. In the form below, note which server, firewall, or workstation is down, what changed recently, and how many staff are blocked.',
    managed: '<strong>Managed IT Ownership:</strong> Share your approximate user/server count, whether you run on-site Windows Server or Microsoft 365, and what is prompting a change.',
    compliance: '<strong>Cyber Insurance or HIPAA Readiness:</strong> Mention your renewal or audit deadline and whether you have an insurer questionnaire or gap list ready to review.',
    automation: '<strong>Automation or SaaS Replacement:</strong> Describe the repetitive workflow, spreadsheets, or monthly tool you want to streamline or replace with existing Microsoft 365 / Azure tools.',
    rescue: '<strong>48-Hour Website Rescue:</strong> Paste your website URL and list up to five specific repairs (or ask about migrating off a high-maintenance WordPress stack).'
  };
  var select = document.getElementById('service-select');
  var guidance = document.getElementById('service-guidance');
  var section = document.getElementById('urgent');
  if (!select || !guidance) return;

  function renderGuidance() {
    var val = select.value;
    guidance.innerHTML = messages[val] || 'Include the service you need, what changed, and any deadline in your message below.';
    guidance.classList.toggle('is-urgent', val === 'urgent');
  }

  function applyHash() {
    if (window.location.hash === '#urgent') {
      select.value = 'urgent';
      renderGuidance();
      if (section) {
        section.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }
  }

  select.addEventListener('change', renderGuidance);
  window.addEventListener('hashchange', applyHash);
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', applyHash);
  } else {
    applyHash();
  }
})();
</script>

<div id="wufoo-z9cbgzd0wxkahu" class="contact-form"></div>
<script type="text/javascript">
var z9cbgzd0wxkahu;
(function(d, t) {
  var s = d.createElement(t), options = {
    'userName':'computerworksofukiah',
    'formHash':'z9cbgzd0wxkahu',
    'autoResize':true,
    'height':'557',
    'async':true,
    'host':'wufoo.com',
    'header':'hide',
    'ssl':true
  };
  s.src = 'https://www.wufoo.com/scripts/embed/form.js';
  s.onload = s.onreadystatechange = function() {
    var rs = this.readyState;
    if (rs && rs != 'complete' && rs != 'loaded') return;
    try { z9cbgzd0wxkahu = new WufooForm(); z9cbgzd0wxkahu.initialize(options); z9cbgzd0wxkahu.display(); } catch (e) {}
  };
  var scr = d.getElementsByTagName(t)[0], par = scr.parentNode;
  par.insertBefore(s, scr);
})(document, 'script');
</script>
