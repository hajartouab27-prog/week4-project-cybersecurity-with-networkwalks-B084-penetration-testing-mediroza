# week4-project-cybersecurity-with-networkwalks-B084-penetration-testing-mediroza

# Project Overview

This project presents the results of an authorized penetration testing exercise carried out on the MediRoza Hospital website within the framework of the NetworkWalks cybersecurity training program.

The main purpose of this assessment was to evaluate the website's security posture by exploring potential vulnerabilities, reviewing authentication and access-control mechanisms, examining publicly available resources, and determining possible risks to sensitive information.

# Project Objectives

The assessment was designed to achieve the following objectives:

- Gather information about the target domain and identify accessible network services.

- Evaluate authentication procedures and examine how the application processes user input.

- Investigate the security of the patient portal and access to confidential laboratory documents.

- Examine the password protection mechanisms applied to PDF files.

- Explore publicly available directories and other server-side resources.

- Detect possible exposure of confidential information through an accessible database backup.

- Evaluate the discovered security issues and develop appropriate mitigation strategies.

# Tools and Technologies

The following tools and resources were employed throughout the assessment:

| Tool | Main Function |
| --- | --- |
WHOIS | Retrieve domain ownership and registration details. |
DNSRecon | Collect and analyze DNS records. |
WhatWeb | Identify technologies and software used by the website.|
WAFW00F | Investigate the possible presence of a Web Application Firewall. |
Nmap | Discover open ports and running network services. |
CURL | Examine HTTP responses, headers, and redirects. |
Browser Developer Tools | Inspect login forms, authentication requests, and session configurations. |
NetworkWalks Hash Calculator | Extract password-related hash information from PDF documents. |
NetworkWalks Password Cracker | Attempt to recover PDF passwords. |
RockYou Wordlist | Supply additional password candidates during recovery attempts. |

# Main Stages of the Assessment

## 1. Reconnaissance and Initial Access

The first stage involved collecting information about the target website and examining its externally accessible components. The activities included:

- Gathering domain registration details and DNS information.

- Scanning the target to identify available ports and services.

- Exploring accessible website pages and identifying login interfaces.

- Reviewing authentication behaviour and input-processing mechanisms.

- Investigating the patient portal and its access restrictions.

## 2. PDF Document Password Analysis

The second stage concentrated on evaluating the protection applied to the laboratory report PDFs obtained during the assessment. The process involved:

- Extracting password hashes and examining the available PDF security information.

- Performing password recovery attempts with the NetworkWalks tools.

- Using the RockYou password dictionary to expand the range of tested candidates.

## 3. Investigation of Sensitive Information Exposure

Following the document analysis, additional investigation was conducted to determine whether other confidential resources were accessible through the website. This stage included:

- Reviewing files and information collected during the previous activities.

- Examining the website's robots.txt file for references to additional server paths.

- Exploring publicly accessible directories and locating an outdated database backup.

- Inspecting the backup's contents, particularly employee compensation records and shareholder details.

## 4. Security Risk Evaluation

The identified weaknesses were reviewed according to their potential consequences for the confidentiality and security of the hospital's information.

Each finding was assigned a severity level to help establish remediation priorities:

- Critical: Issues that may result in significant exposure of confidential information.

- High: Weaknesses that could have a substantial security impact.

- Medium: Vulnerabilities that may facilitate further attacks or information disclosure.

- Low: Issues with a comparatively limited impact.

## 5. Mitigation Strategies

The final stage focused on developing corrective measures for the weaknesses identified during the investigation. The proposed improvements addressed several security areas, including the protection of database backups, access restrictions for confidential documents, session-cookie configuration, and the handling of application errors.

# Summary of Major Findings

The investigation revealed several security weaknesses that could affect the protection of the hospital's information systems:

- Database information exposure: An outdated database backup was accessible and contained employee-related records, including salary information, as well as shareholder details.

- Restricted document accessibility: Three laboratory report PDFs were successfully retrieved from the patient portal during the assessment.

- Directory listing exposure: Publicly accessible directory contents revealed information about the website's internal file structure.

- Session management weakness: The PHP session cookie was configured without the HttpOnly security attribute.

- Technical information disclosure: PHP/MySQL error messages exposed details about the application's backend implementation.

- Authentication information leakage: Login responses displayed specific error messages that could reveal information about authentication attempts.

These findings demonstrate the importance of implementing stronger access controls, protecting sensitive resources, and adopting appropriate security configurations to reduce the possibility of unauthorized information access.
