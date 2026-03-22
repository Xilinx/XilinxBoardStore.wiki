<h1>Board File Validation &amp; Debugging Guide</h1>

<p><em>Reference for Contributors</em></p>

<hr/>

<h2>Purpose</h2>

<p>
This document provides a <strong>pre‑submission validation checklist</strong> for contributors
adding or updating platform board files. Its goal is to help contributors identify and resolve
common issues locally <strong>before opening a pull request</strong>.
</p>

<p>This guide applies to:</p>
<ul>
  <li>Platform board files hosted in public GitHub repositories</li>
  <li>Contributors validating board structure, metadata, and consistency</li>
  <li>Pull requests that introduce new boards or update existing ones</li>
</ul>

<hr/>

<h2>Scope</h2>

<p>This guide covers:</p>
<ul>
  <li>Required board file structure</li>
  <li>Common validation failures</li>
  <li>Local checks contributors can perform prior to submission</li>
</ul>

<p>This guide does <strong>not</strong> cover:</p>
<ul>
  <li>CI/CD or automation pipelines</li>
  <li>Tooling, paths, or enterprise processes</li>
  <li>Maintainer‑only or reviewer‑specific workflows</li>
</ul>

<hr/>

<h2>Required Board File Structure</h2>

<p>
A valid platform board directory must contain the following files,
all located in the <strong>same folder</strong>:
</p>

<table>
  <thead>
    <tr>
      <th align="left">File</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>board.xml</code></td>
      <td>Primary board definition</td>
    </tr>
    <tr>
      <td><code>part0_pins.xml</code></td>
      <td>Logical‑to‑physical pin mapping</td>
    </tr>
    <tr>
      <td><code>preset.xml</code></td>
      <td>Predefined IP configuration values</td>
    </tr>
  </tbody>
</table>

<p>
<strong>All three files are required.</strong>  
If any file is missing or placed in a subdirectory, the board may not be recognized correctly.
</p>

<hr/>

<h2>Board File Responsibilities</h2>

<h3><code>board.xml</code></h3>
<ul>
  <li>Declares board‑level components</li>
  <li>Describes supported interfaces</li>
  <li>Specifies preferred IP for implementing those interfaces</li>
  <li>Maps logical interface ports to physical pins</li>
  <li>Includes board identification metadata</li>
</ul>

<h3><code>part0_pins.xml</code></h3>
<ul>
  <li>Maps logical pin names referenced by the board definition</li>
  <li>Resolves them to physical device package pins</li>
</ul>

<h3><code>preset.xml</code></h3>
<ul>
  <li>Defines default IP configuration values</li>
  <li>Is applied automatically when IP is instantiated from the catalog</li>
</ul>

<hr/>

<h2>Pre‑Submission Validation Checklist</h2>

<p>Use the checklist below before opening a pull request.</p>

<h3>1. File Presence and Location</h3>

<h4>✅ Verify</h4>
<ul>
  <li>All required files exist</li>
  <li>All files are located in the same directory</li>
</ul>

<p><strong>Correct</strong></p>
<pre>
boards/&lt;vendor&gt;/&lt;board_name&gt;/
├── board.xml
├── part0_pins.xml
└── preset.xml
</pre>

<p><strong>Incorrect</strong></p>
<ul>
  <li>Missing <code>preset.xml</code></li>
  <li>Files split across multiple subdirectories</li>
</ul>

<hr/>

<h3>2. Board Identification Fields (<code>board.xml</code>)</h3>

<h4>✅ Verify</h4>
<ul>
  <li>Root <code>&lt;board&gt;</code> element is present</li>
  <li>Required identification fields are defined:
    <ul>
      <li>Vendor</li>
      <li>Board name</li>
      <li>Display name</li>
      <li>File / schema version</li>
    </ul>
  </li>
  <li>Compatible board revisions are explicitly listed</li>
</ul>

<h4>⚠️ Common Issue</h4>
<ul>
  <li>
    Missing revision compatibility information
    &rarr; board may be rejected during validation
  </li>
</ul>

<hr/>

<h3>3. Interface and Port Mapping</h3>

<h4>✅ Verify</h4>
<ul>
  <li>All declared interfaces define logical ports</li>
  <li>Every logical port is mapped to a physical pin</li>
  <li>No unused or orphaned interfaces remain</li>
</ul>

<h4>⚠️ Common Issue</h4>
<ul>
  <li>
    Logical ports declared but never mapped
    &rarr; connectivity validation failures
  </li>
</ul>

<hr/>

<h3>4. Pin Mapping Consistency (<code>part0_pins.xml</code>)</h3>

<h4>✅ Verify</h4>
<ul>
  <li>Every pin referenced by <code>board.xml</code> exists in the pins file</li>
  <li>Pin names resolve to valid physical package pins</li>
</ul>

<h4>⚠️ Common Issue</h4>
<ul>
  <li>
    Typographical errors or mismatches in pin names between files
    &rarr; I/O assignment failures
  </li>
</ul>

<hr/>

<h3>5. Preset Alignment (<code>preset.xml</code>)</h3>

<h4>✅ Verify</h4>
<ul>
  <li>Presets correspond to declared interfaces</li>
  <li>No unused or stale preset entries remain</li>
</ul>

<h4>⚠️ Common Issue</h4>
<ul>
  <li>
    Presets defined for interfaces no longer present in the board definition
  </li>
</ul>

<hr/>

<h3>6. Debug Artifact Hygiene</h3>

<h4>🚫 Do Not Include in Commits</h4>
<ul>
  <li>Tool‑generated logs or journals (<code>*.log</code>, <code>*.jou</code>)</li>
  <li>Temporary run artifacts (<code>*.str</code>)</li>
  <li>Backup or editor‑generated files</li>
</ul>

<p>
These files are intended for <strong>local debugging only</strong> and must never be included
in a pull request.
</p>

<hr/>

<h2>Common Reasons Pull Requests Are Rejected</h2>

<table>
  <thead>
    <tr>
      <th align="left">Category</th>
      <th align="left">Typical Cause</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Structure</td>
      <td>Missing required files</td>
    </tr>
    <tr>
      <td>Mapping</td>
      <td>Unmapped logical ports</td>
    </tr>
    <tr>
      <td>Pins</td>
      <td>Pin names not defined in pins file</td>
    </tr>
    <tr>
      <td>Presets</td>
      <td>Stale or mismatched preset data</td>
    </tr>
    <tr>
      <td>Hygiene</td>
      <td>Debug artifacts committed</td>
    </tr>
  </tbody>
</table>

<hr/>

<h2>Recommended Pre‑PR Practices</h2>

<ul>
  <li>Validate file structure before submission</li>
  <li>Review mappings carefully after interface changes</li>
  <li>Keep commits minimal and focused</li>
  <li>Avoid bundling unrelated changes</li>
  <li>Re‑check directory layout before pushing</li>
</ul>

<hr/>

<h2>Contribution Expectations</h2>

<p>
By submitting a pull request, contributors are expected to:
</p>

<ul>
  <li>Ensure required board files are complete and consistent</li>
  <li>Validate basic structure and mappings locally</li>
  <li>Submit only board‑relevant content</li>
</ul>

<p>
Following this guide significantly improves review turnaround time and reduces rework.
</p>

<hr/>

<h2>Reference Repositories</h2>

<ul>
  <li>
    <strong>Xilinx / XilinxBoardStore</strong><br/>
    https://github.com/Xilinx/XilinxBoardStore
  </li>
</ul>