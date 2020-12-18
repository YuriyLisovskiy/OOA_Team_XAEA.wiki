Threat model
# Threat Modeling Report

<span tabindex="0">Created on 17.12.2020 14:47:22</span>

### Threat Model Summary:

<table>

<tbody>

<tr tabindex="0" role="row">

<td>Not Started</td>

<td>0</td>

</tr>

<tr tabindex="0" role="row">

<td>Not Applicable</td>

<td>1</td>

</tr>

<tr tabindex="0" role="row">

<td>Needs Investigation</td>

<td>5</td>

</tr>

<tr tabindex="0" role="row">

<td>Mitigation Implemented</td>

<td>4</td>

</tr>

<tr tabindex="0" role="row">

<td>Total</td>

<td>10</td>

</tr>

<tr tabindex="0" role="row">

<td>Total Migrated</td>

<td>0</td>

</tr>

</tbody>

</table>

* * *

## Diagram: Diagram 1

![Diagram 1 diagram screenshot](https://i.imgur.com/pg5T5nx.png)

### Diagram 1 Diagram Summary:

<table>

<tbody>

<tr tabindex="0" role="row">

<td>Not Started</td>

<td>0</td>

</tr>

<tr tabindex="0" role="row">

<td>Not Applicable</td>

<td>1</td>

</tr>

<tr tabindex="0" role="row">

<td>Needs Investigation</td>

<td>5</td>

</tr>

<tr tabindex="0" role="row">

<td>Mitigation Implemented</td>

<td>4</td>

</tr>

<tr tabindex="0" role="row">

<td>Total</td>

<td>10</td>

</tr>

<tr tabindex="0" role="row">

<td>Total Migrated</td>

<td>0</td>

</tr>

</tbody>

</table>

### Interaction: HTTPS

![HTTPS interaction screenshot](https://i.imgur.com/e0aXpgz.png)

<div class="threat">

#### <span>1\. Data Flow HTTPS Is Potentially Interrupted</span> [State: Needs Investigation] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Denial Of Service</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">An external agent interrupts data flowing across a trust boundary in either direction.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

<div class="threat">

#### <span>2\. External Entity Browser Potentially Denies Receiving Data</span> [State: Needs Investigation] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category:</b></td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Repudiation</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">Browser claims that it did not receive data from a process on the other side of the trust boundary. Consider using logging or auditing to record the source, time, and summary of the received data.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

<div class="threat">

#### <span>3\. Spoofing of the Browser External Destination Entity</span> [State: Not Applicable] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Spoofing</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">Browser may be spoofed by an attacker and this may lead to data being sent to the attacker's target instead of Browser. Consider using a standard authentication mechanism to identify the external entity.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

### Interaction: HTTPS

![HTTPS interaction screenshot](https://i.imgur.com/LQOdB9I.png)

<div class="threat">

#### <span>4\. Elevation Using Impersonation</span> [State: Mitigation Implemented] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Elevation Of Privilege</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">Web Application may be able to impersonate the context of Browser in order to gain additional privilege.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

<div class="threat">

#### <span>5\. Elevation by Changing the Execution Flow in Web Application</span> [State: Mitigation Implemented] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Elevation Of Privilege</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">An attacker may pass data into Web Application in order to change the flow of program execution within Web Application to the attacker's choosing.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

<div class="threat">

#### <span>6\. Web Application May be Subject to Elevation of Privilege Using Remote Code Execution</span> [State: Mitigation Implemented] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Elevation Of Privilege</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">Browser may be able to remotely execute code for Web Application.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

<div class="threat">

#### <span>7\. Data Flow HTTPS Is Potentially Interrupted</span> [State: Needs Investigation] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Denial Of Service</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">An external agent interrupts data flowing across a trust boundary in either direction.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

<div class="threat">

#### <span>8\. JavaScript Object Notation Processing</span> [State: Needs Investigation] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Tampering</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">If a dataflow contains JSON, JSON processing and hijacking threats may be exploited.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

<div class="threat">

#### <span>9\. Potential Process Crash or Stop for Web Application</span> [State: Mitigation Implemented] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Denial Of Service</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">Web Application crashes, halts, stops or runs slowly; in all cases violating an availability metric.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

<div class="threat">

#### <span>10\. Potential Data Repudiation by Web Application</span> [State: Needs Investigation] [Priority: High]

<table role="grid">

<tbody>

<tr>

<td id="threat-title-category" role="rowheader" tabindex="0"><b>Category</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-category">Repudiation</td>

</tr>

<tr>

<td id="threat-title-description" role="rowheader" tabindex="0"><b>Description</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-description">Web Application claims that it did not receive data from a source outside the trust boundary. Consider using logging or auditing to record the source, time, and summary of the received data.</td>

</tr>

<tr>

<td id="threat-title-justification" role="rowheader" tabindex="0"><b>Justification</b>:</td>

<td class="infotd" tabindex="0" role="gridcell" headers="threat-title-justification"><no mitigation provided></td>

</tr>

</tbody>

</table>

</div>

[< Resiliency Model](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Resiliency-Model) | [Hosted Service >](https://github.com/YuriyLisovskiy/OOA_Team_XAEA/wiki/Hosted-Service)