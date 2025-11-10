<h1>Tables</h1>
<h2>Example</h2>
<p><a href="http://127.0.0.1:5000/tables">http://127.0.0.1:5000/tables</a></p>
<blockquote>
<p>ADOcare/templates/dev/tables.html</p>
</blockquote>
<pre><code class="language-html">{% from &quot;components/tables.html&quot; import Table %}

{% block content %}

{{ Table(
	id=&quot;table-select-edit&quot;,
	type=&quot;Select-Edit&quot;,
	columns=columns,
	data=doctors,
	search=True,
	delete=True,
	create=True,
	database=&quot;B&quot;
) }}

{% endblock %}
</code></pre>
<h3>Data example</h3>
<pre><code class="language-html">columns = [
{&quot;key&quot;: &quot;title&quot;, &quot;label&quot;: &quot;Titul&quot;},
{&quot;key&quot;: &quot;name&quot;, &quot;label&quot;: &quot;Meno&quot;},
{&quot;key&quot;: &quot;surname&quot;, &quot;label&quot;: &quot;Priezvisko&quot;},
{&quot;key&quot;: &quot;pzs&quot;, &quot;label&quot;: &quot;Kód PZS&quot;, &quot;disabled&quot;: True},
{&quot;key&quot;: &quot;zpr&quot;, &quot;label&quot;: &quot;Kód ZPR&quot;}
]
</code></pre>
<pre><code class="language-html">doctors = [
{&quot;id&quot;: 1, &quot;title&quot;: &quot;MUDr.&quot;, &quot;name&quot;: &quot;Ján&quot;, &quot;surname&quot;: &quot;Lupták&quot;, &quot;pzs&quot;: &quot;PZS-001&quot;, &quot;zpr&quot;: &quot;ZPR-302&quot;, &quot;favourite&quot;: True},
{&quot;id&quot;: 2, &quot;title&quot;: &quot;MUDr.&quot;, &quot;name&quot;: &quot;Eva&quot;, &quot;surname&quot;: &quot;Horváthová&quot;, &quot;pzs&quot;: &quot;PZS-002&quot;, &quot;zpr&quot;: &quot;ZPR-314&quot;}
]
</code></pre>
<h1>Properties</h1>
<h3>Table properties</h3>

Prop | Type | Default | Purpose
-- | -- | -- | --
id | string | null | null
type | string | "" | Controls which action columns render (seeModes).
columns | array<object> | [] | Column definitions (seeColumn schema).
data | array<object | object-like> | []
search | boolean | false | Renders search box ([data-table-search-input]).
delete | boolean | false | Renders Delete button (#delete).
create | boolean | false | Renders Create button (#create).
id_key | string | "id" | Field name used as each row's ID.
database | string | null | null


<h1>Files</h1>
<blockquote>
<p>ADOcare/templates/components/tables.html</p>
</blockquote>
<blockquote>
<p>ADOcare/static/js/components/tables.js</p>
</blockquote>
<blockquote>
<p>ADOcare/static/css/components/tables.css</p>
</blockquote>
<!-- notionvc: 348ed100-171f-443d-ac56-09c1ec67e103 -->