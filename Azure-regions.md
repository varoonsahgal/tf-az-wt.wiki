<html><head></head><body><p>Correct — <strong>Azure does <em>not</em></strong> display the selected region in the top right of the portal like AWS does.</p>
<h3>Key differences:</h3>

Feature | AWS Console | Azure Portal
-- | -- | --
Region visibility | Shown in top-right (e.g., US East (N. Virginia)) | Not shown globally in UI
Region selection | Affects most services globally in the UI | Set per resource during creation
Regional context | Console actions and resources often scoped to a selected region | Portal actions are not region-scoped by default


<h3>In Azure:</h3>
<ul>
<li>
<p><strong>You choose the region when you create a resource</strong>, like a VM or Storage Account.</p>
</li>
<li>
<p>There's <strong>no global region selector</strong> in the portal because:</p>
<ul>
<li>
<p>Azure resources are often managed <strong>within Resource Groups</strong>, which can span multiple regions.</p>
</li>
<li>
<p>Many services are <strong>global or region-independent</strong>, like Azure Active Directory, Azure DevOps, and Microsoft Entra.</p>
</li>
</ul>
</li>
</ul>
<h3>How to check the region for a resource:</h3>
<ul>
<li>
<p>Open the resource (e.g., a VM or Storage Account).</p>
</li>
<li>
<p>Look for the <strong>“Location”</strong> field in the overview pane.</p>
</li>
<li>
<p>Or use <strong>Azure CLI</strong>:</p>
<pre><code class="language-bash">az resource show --name &lt;resource-name&gt; --resource-group &lt;rg-name&gt; --query location
</code></pre>
</li>
</ul></body></html>