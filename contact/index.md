---
title: Contact
nav:
  order: 5
  tooltip: Email, address, and location
---

# {% include icon.html icon="fa-regular fa-envelope" %}Contact

**Accepted and current VIBRE graduate students**

If you're already in Columbia University's VIBRE PhD program in any track, please send me a message, and I'd be happy to set up a meeting.

{%
  include button.html
  icon="fa-regular fa-envelope"
  text="VIBRE student contact form"
  tooltip="Opens the VIBRE student contact form"
  link="https://docs.google.com/forms/d/1cqNVYoK76hi1JcGPNg5b1W6pKn1mYtH42o_ehS_8A9Y/viewform"
%}

**Postdoctoral fellow, technician, and prospective graduate student positions**

Interested in joining the lab? Send a message and your CV (requires google account sign in). If you're a prospective PhD student, please also apply to Columbia's VIBRE graduate program. I have limited influence on admissions. Uploading a CV requires signing in to a Google account.

{%
  include button.html
  icon="fa-regular fa-envelope"
  text="Position inquiry form"
  tooltip="Opens the position inquiry form, with CV upload"
  link="https://docs.google.com/forms/d/166E5dKsMkcyPR402GqGaiDq-aei3_WO0HIg4o_cce7I/viewform"
%}

**All other inquiries**

{%
  include button.html
  icon="fa-regular fa-envelope"
  text="General contact form"
  tooltip="Opens our general contact form"
  link="https://forms.gle/qSbvzNjek1mUKmno8"
%}

{%
  include button.html
  type="phone"
  text="(555) 867-5309"
  link="+1-555-867-5309"
%}
{%
  include button.html
  type="address"
  tooltip="Our location on Google Maps for easy navigation"
  link="https://www.google.com/maps"
%}

{% include section.html %}

{% capture col1 %}

{%
  include figure.html
  image="images/photo.jpg"
  caption="Lorem ipsum"
%}

{% endcapture %}

{% capture col2 %}

{%
  include figure.html
  image="images/photo.jpg"
  caption="Lorem ipsum"
%}

{% endcapture %}

{% include cols.html col1=col1 col2=col2 %}

{% include section.html dark=true %}

{% capture col1 %}
Lorem ipsum dolor sit amet  
consectetur adipiscing elit  
sed do eiusmod tempor
{% endcapture %}

{% capture col2 %}
Lorem ipsum dolor sit amet  
consectetur adipiscing elit  
sed do eiusmod tempor
{% endcapture %}

{% capture col3 %}
Lorem ipsum dolor sit amet  
consectetur adipiscing elit  
sed do eiusmod tempor
{% endcapture %}

{% include cols.html col1=col1 col2=col2 col3=col3 %}
