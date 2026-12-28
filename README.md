![Japheth Ogdoc · @Jdos02 — An illustrated CubeSat above a coastline](jdos-banner.png)

<p align="center">
  <strong>Software &amp; data engineering &nbsp; · &nbsp; Embedded systems &nbsp; · &nbsp; Security research</strong><br>
  <a href="https://www.linkedin.com/in/japheth-ogdoc">LinkedIn</a> &nbsp; / &nbsp;
  <a href="mailto:jap.doss2002@gmail.com">Email</a> &nbsp; / &nbsp;
  <a href="https://x.com/Jdos02">X</a>
</p>

I'm **Japheth**, an electronics engineering student at **MSU–IIT** in the Philippines, specializing in microelectronics and telecommunications. I build offline apps, train models for microcontrollers and review wallet firmware.

## Selected projects

<table>
  <tr>
    <th width="50%" align="left"><a href="https://github.com/Jdos02/DAONG">DAONG ↗</a><br>Offline disaster response</th>
    <th width="50%" align="left"><a href="https://github.com/Jdos02/Maya-7-CubeSat">MAYA-7 ↗</a><br>CubeSat image classification</th>
  </tr>
  <tr>
    <td align="center"><a href="daong-dashboard.png"><img width="100%" src="daong-dashboard.png" alt="DAONG dashboard showing check-ins, open SOS requests and facility status"></a></td>
    <td align="center"><a href="maya-memory.png"><img width="100%" src="maya-memory.png" alt="X-CUBE-AI memory estimates for five models against a 2 MiB flash limit"></a></td>
  </tr>
  <tr>
    <td valign="top">I indexed <strong>55,829 facility records</strong> in SQLite so residents can find nearby sites without mobile data. I also worked on the municipal dashboard and its ESP32 text alert gateway.</td>
    <td valign="top">For our thesis, we compared <strong>five models</strong> for spotting coastlines in satellite images. Our early fusion model combined RGB and near-infrared data in an estimated <strong>1.49 MiB</strong> of flash, 49% less than late fusion.</td>
  </tr>
  <tr>
    <td valign="top"><code>SQL</code> <code>PostGIS</code> <code>Flutter</code> <code>ESP32</code></td>
    <td valign="top"><code>Python</code> <code>PyTorch</code> <code>ONNX</code> <code>STM32</code></td>
  </tr>
  <tr>
    <td><a href="https://github.com/Jdos02/DAONG">Project walkthrough</a> · <a href="https://daong-lgu.pages.dev">Web portal</a></td>
    <td><a href="https://github.com/Jdos02/Maya-7-CubeSat">Research &amp; test results</a></td>
  </tr>
</table>

<details>
<summary><strong>DAONG SQL example · How do you avoid counting the same delivery twice?</strong></summary>

A modem can time out even when the recipient gets the text. In DAONG, that makes a retry risky. This small SQLite example shows how to check for independent confirmation before deciding which jobs need review.

```sql
WITH jobs (municipality, job_id) AS (
    VALUES ('A', 2), ('A', 3), ('B', 3)
),
confirmations (municipality, job_id) AS (
    VALUES ('A', 2), ('A', 2), ('B', 3)
)
SELECT j.municipality, j.job_id,
       CASE WHEN EXISTS (
           SELECT 1
           FROM confirmations AS c
           WHERE c.municipality = j.municipality
             AND c.job_id = j.job_id
       ) THEN 'confirmed' ELSE 'needs_review' END AS status
FROM jobs AS j
ORDER BY j.municipality, j.job_id;
```

**Three jobs, two confirmed.** The duplicate confirmation for A/2 counts once. Matching the municipality as well as the job ID keeps B/3 from clearing A/3. All records above are fictional.

</details>

## Security research

**Does the wallet sign exactly what it showed the user?** I trace transactions from the confirmation screen to the signing code in Web3 wallets and hardware wallet firmware.

I check how Solana programs validate account ownership and how PostgreSQL policies separate one customer’s data from another’s. I report findings privately to maintainers.

[Read my public CTF and workshop write-ups →](https://github.com/Jdos02/security-research)

## Tools I work with

| Area | Tools |
| --- | --- |
| Data and backend | Python, SQL, PostgreSQL, PostGIS, SQLite, Supabase, Deno |
| Applications | TypeScript, React, Dart, Flutter, Kotlin |
| Embedded systems | C, C++, STM32, ESP32, FPGA, Linux |
| Model development | PyTorch, ONNX, QGIS, ESA SNAP |
| Code review | Rust, C, Python, TypeScript |

**Contact** &nbsp; [jap.doss2002@gmail.com](mailto:jap.doss2002@gmail.com) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/japheth-ogdoc) &nbsp; · &nbsp; [@Jdos02](https://x.com/Jdos02)
