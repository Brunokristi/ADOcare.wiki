<h1>Toasts</h1>
<p>Used to display success and error messages</p>

<h2>Properties</h2>

Property | Type | Default | Description
-- | -- | -- | --
message | string | — | Text displayed in the toast
type | 'success' or 'error' | 'success' | Defines color + icon
timeout | number (ms) | 5000 | Time before auto-removal


<h2>How to use</h2>
<p><code>toast.success(&quot;Message&quot;);  toast.error(&quot;Message&quot;);  toast.show({ message: &quot;Message&quot;, type: &quot;success&quot;, timeout: 3000 });</code></p>
<!-- notionvc: fb85ce9b-72fc-434e-8f65-e1a5832499c7 -->