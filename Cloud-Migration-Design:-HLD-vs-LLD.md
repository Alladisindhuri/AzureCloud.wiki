# <HTML><HEAD></HEAD><BODY><!--StartFragment --><p>Cloud Migration Design: HLD vs LLD</p>
<p>📘 Introduction</p>
<p>In any cloud migration project, design documentation is critical for clarity, governance, and successful execution. We distinguish between <strong>High-Level Design (HLD)</strong> and <strong>Low-Level Design (LLD)</strong>.<br/>
This document explains both, their differences, and how they apply in cloud migration.</p>
<p></p>
<p>🏗 High-Level Design (HLD)</p>
<p>HLD provides the <strong>blueprint</strong> of the migration. It focuses on <em>architecture, strategy, and alignment with business goals</em>.</p>
<p>Purpose</p>
<ul><li>Define migration objectives (scalability, cost optimization, security).</li>
<li>Provide a clear architectural vision.</li>
<li>Align stakeholders on scope and approach.</li>
</ul>
<p>Key Components</p>
<ul><li>Target cloud architecture (single-cloud, hybrid, or multi-cloud).</li>
<li>Network topology (VPCs, subnets, peering).</li>
<li>Identity & access model (IAM hierarchy, roles).</li>
<li>Service mapping (on-prem workloads → cloud services).</li>
</ul>
<p>Audience</p>
<ul><li>Cloud architects</li>
<li>Project managers</li>
<li>Stakeholders</li>
</ul>
<p></p>
## <p>⚙️ Low-Level Design (LLD)</p>
<p>LLD translates the HLD into <strong>technical specifications and implementation steps</strong>. It is the construction manual for engineers.</p>
<p>Purpose</p>
<ul><li>Provide exact technical details for deployment.</li>
<li>Ensure reproducibility and compliance.</li>
<li>Serve as a reference for troubleshooting and audits.</li>
</ul>
<p>Key Components</p>
<ul><li>CIDR ranges, firewall/security list rules, routing tables.</li>
<li>VM instance types, storage tiers, autoscaling policies.</li>
<li>IAM roles, policies, and least-privilege assignments.</li>
<li>Step-by-step migration runbooks (CLI commands, Terraform scripts).</li>
</ul>
<p>Audience</p>
<ul><li>Cloud engineers</li>
<li>DevOps teams</li>
<li>Administrators</li>
</ul>
<p></p>

<p></p>
<p>⚠️ Best Practices</p>
<ul><li>Always <strong>create HLD first</strong>, then refine into LLD.</li>
<li>Maintain traceability between HLD and LLD.</li>
<li>Use diagrams in HLD and detailed runbooks in LLD.</li>
<li>Review both documents regularly to ensure alignment with evolving cloud services.</li>
</ul>
<p></p>
<p>📌 Conclusion</p>
<p>Think of <strong>HLD as the migration blueprint</strong> and <strong>LLD as the construction manual</strong>. Both are essential for a successful cloud migration.<br/>
By documenting them clearly, we enable governance, reduce risks, and empower teams to execute migrations with confidence.</p>
<p></p>
<p>This is now <strong>Wiki-ready</strong>: structured, concise, and professional, with you as the author.</p>
<p>Would you like me to also create a <strong>template skeleton</strong> (with empty sections) so your team can reuse it for future migrations, filling in details project by project?</p>
<!--EndFragment --></BODY></HTML>