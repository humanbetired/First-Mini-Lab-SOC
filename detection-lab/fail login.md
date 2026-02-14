# Failed Login Detection Lab

## Objective
Detect brute force login attempts.

## Attack Simulation

Run in Windows PowerShell:

runas /user:fakeuser cmd

Enter wrong password multiple times.

## Result

Wazuh detected failed login attempts.

Rule triggered:
Rule ID: 6106

Severity: Level 3