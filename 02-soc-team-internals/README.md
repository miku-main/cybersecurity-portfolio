# SOC Team Internals

## Overview

This section documents what I learned about how a Security Operations Center (SOC) operates and the responsibilities of a Level 1 SOC analyst.

The TryHackMe room introduced the basic SOC workflow, including alert triage, classification, escalation concepts, and a simulated phishing alert investigation.

## SOC Responsibilities

A Security Operations Center is responsible for monitoring an organization's environment and responding to potential security threats.

Some of the common SOC responsibilities include:

 - Monitoring security alerts
 - Investigating suspicious activity
 - Reviewing security events and logs
 - Determining whether alerts are legitimate threats
 - Closing false positive alerts
 - Escalating incidents when necessary
 - Documenting investigation findings

## Level 1 SOC Analyst

A level 1 SOC analyst is typically responsible for the initial review of the security alerts.

This includes:

- Reviewing incoming alerts
- Gathering basic information about the activity
- Determining whether the alert is suspicious
- Classifying alerts
- Closing false positive
- Escalating confirmed or more complex incidents
- Documenting the reasoning behind decisions

## Alert Classification

This is about classifying security alerts as either true positives or false positives.

### True Positive 

A true positive occurs when a security alert correctly identifies suspicious or malicious activity.

### False Positive

A false positive occurs when a security alert is triggered by legitimate or expected activity.

Analyst should review the available evidence before deciding whether it's true or false positive.

## Hands-On SOC Simulation

A simulated level 1 SOC phishing alert investigation

Scenario objectives
- Monitor and analyze real-time alerts.
- Identify and document critical events such as suspicious emails and attachments.
- Create detailed case reports based on my observations to help the team understand the full scope of alerts and malicious activity.

