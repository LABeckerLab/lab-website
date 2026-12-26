---
title: Contact
nav:
  order: 5
  tooltip: Email, address, and location
---

# {% include icon.html icon="fa-regular fa-envelope" %}Contact

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor
incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis
nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.

<!-- Contact form: sign up free at formspree.io, create a form, and replace
     your-form-id-goes-here below with your form's ID. Messages go to your
     inbox without your email address appearing anywhere on the site. -->
<form action="https://formspree.io/f/your-form-id-goes-here" method="POST" style="max-width: 600px; margin: 2rem auto;">
  <p><label>Your name<br><input type="text" name="name" required style="width: 100%;"></label></p>
  <p><label>Your email<br><input type="email" name="email" required style="width: 100%;"></label></p>
  <p><label>Message<br><textarea name="message" rows="6" required style="width: 100%;"></textarea></label></p>
  <!-- hidden spam trap: real visitors never fill this in -->
  <input type="text" name="_gotcha" style="display: none;" tabindex="-1" autocomplete="off">
  <p><button type="submit">Send message</button></p>
</form>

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
