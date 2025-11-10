<h1>Buttons</h1>
<h1>Example</h1>
<p><a href="http://127.0.0.1:5000/buttons">http://127.0.0.1:5000/buttons</a></p>
<blockquote>
<p>ADOcare/templates/dev/buttons.html</p>
</blockquote>
<pre><code class="language-html">{% from &quot;components/buttons.html&quot; import Button %}

{% block content %}

{{ Button(text=&quot;Prihlásiť sa&quot;, style=&quot;Normal&quot;, intent=&quot;primary&quot;, icon=&quot;bi-arrow-right&quot;) }}

{% endblock %}
</code></pre>
<h1>Properties</h1>

Prop | Type | Default | Description
-- | -- | -- | --
id | string | None | None
text | string | "" | Visible label inside the button (<span class="c-btn__text">).
href | string | None | None
type | string | "button" | Button type attribute (button, submit, etc.). Ignored when href is used.
intent | string | "primary" | Visual intent: "primary", "secondary", "danger", "disabled", etc. Adds is-{intent} class.
style | string | "Normal" | Visual style variant (e.g. "Icon", "NavbarIcon", etc.). Adds v-{style} class.
icon | string | None | None
tag_text | string | None | None
tooltip | string | None | None
class_ | string | "" | Extra classes appended to the generated class list.


<h1>Files</h1>
<blockquote>
<p>ADOcare/templates/components/buttons.html</p>
</blockquote>
<blockquote>
<p>ADOcare/static/css/components/buttons.css</p>
</blockquote>
<!-- notionvc: e575bef7-9dc9-4e71-91d7-e7fb354b8f5b -->