# FEATURE_GUIDE_TEMPLATE.md
# Feature Documentation Template

This template defines how to write **professional feature documentation**.

Feature documentation explains **a single product capability in detail**.

The purpose of a feature guide is to help users:

- understand what the feature does
- know when to use it
- learn how to use it effectively
- understand limitations and expected behavior
- solve common problems related to the feature

Feature documentation must be written **for end users**, not developers.

The guide must **never reference internal code, modules, APIs, or implementation details**.

---

# Document Metadata

Feature Name:  
Product Version Introduced:  
Last Updated:  

Related Features:  

---

# 1. Feature Overview

Explain the feature in simple terms.

Describe:

• what the feature does  
• what problem it solves  
• why users might need it  

Example:

"Diagnostics Sessions allow users to monitor system communication in real time and analyze device responses."

Avoid technical implementation language.

---

# 2. When to Use This Feature

Explain typical situations where the feature is useful.

Examples:

• monitoring communication behavior  
• diagnosing device issues  
• analyzing message traffic  
• verifying system responses  

This helps users understand the **practical value** of the feature.

---

# 3. Key Capabilities

Provide a short list of what the feature enables.

Example:

With Diagnostics Sessions you can:

• start and stop monitoring sessions  
• capture communication logs  
• filter message streams  
• inspect detailed event information  
• export session data for analysis  

Each capability should be user-visible.

---

# 4. Accessing the Feature

Explain where users find the feature in the interface.

Example:

To access Diagnostics Sessions:

1. Open the **Diagnostics** tab in the main interface
2. Locate the **Session Controls** panel
3. Click **Start Session**

Describe navigation clearly.

---

# 5. How the Feature Works

Explain the **visible behavior** of the feature.

Focus on:

• what happens when the user activates the feature  
• how the interface responds  
• what results the user should expect  

Example:

"When a session starts, the system begins recording communication events and displays them in the trace panel."

Avoid describing internal processing.

---

# 6. Step-by-Step Usage Guide

Provide a complete usage workflow.

Example:

### Starting a Session

1. Navigate to the **Diagnostics** tab
2. Click **Start Session**
3. Select the target device
4. Confirm the connection

Result:

The session begins and messages appear in the trace view.

---

# 7. Feature Workflow Examples

Provide real-world usage scenarios.

Example scenarios:

### Monitoring Device Behavior

Goal: Observe communication during device startup.

Steps:

1. Start a diagnostics session
2. Power on the device
3. Watch messages appear in the trace panel

Expected Result:

Startup communication messages appear in the trace log.

---

# 8. Configuration Options

Explain settings that affect the feature.

For each option describe:

• what it controls  
• when users should change it  
• recommended values if applicable  

Example:

### Session Timeout

Controls how long a session remains active when no activity occurs.

Recommended Use:

Increase this value when monitoring long-running processes.

---

# 9. Understanding the Output

Explain how users should interpret the results produced by the feature.

Examples:

• log messages  
• event entries  
• status indicators  
• warnings or errors  

Example:

"Error messages are highlighted in red to make them easier to identify."

---

# 10. Best Practices

Provide guidance for effective use.

Examples:

• start sessions before triggering system events  
• filter logs to reduce noise  
• export logs when analyzing complex sessions  

Best practices help users avoid confusion and wasted effort.

---

# 11. Limitations

Clearly explain any limitations.

Examples:

• only one active session allowed  
• limited log history size  
• unsupported device types  

Transparency about limitations helps users avoid incorrect assumptions.

---

# 12. Common Mistakes

Describe common user mistakes and how to avoid them.

Example:

Mistake: Starting a session without selecting a device.

Result:

The session may start but no messages appear.

Solution:

Always confirm the target device before starting the session.

---

# 13. Troubleshooting

Help users resolve common issues.

Use this format.

Problem  
Possible Cause  
Solution  

Example:

Problem: No messages appear during a session.

Possible Cause: Device connection is inactive.

Solution: Verify the connection and restart the session.

---

# 14. Frequently Asked Questions

Provide quick answers to common questions.

Examples:

Q: Can multiple sessions run simultaneously?  
A: Currently only one session can run at a time.

Q: Can logs be exported?  
A: Yes. Use the Export option in the session toolbar.

---

# 15. Related Features

List features that work together with this one.

Examples:

• Log Filtering  
• Device Connection  
• Data Export  
• Session History  

Linking related features helps users explore the product more effectively.

---

# Writing Guidelines

Feature documentation must follow these rules:

• write for users, not developers  
• avoid internal system details  
• describe user-visible behavior  
• include realistic examples  
• prioritize clarity and usability  

---

# Quality Checklist

Before finalizing the feature guide, verify:

• the feature purpose is clearly explained  
• the guide includes step-by-step usage instructions  
• examples are included  
• limitations are documented  
• troubleshooting information is provided  

---

# Final Goal

After reading this guide, users should be able to:

• understand what the feature does  
• know when to use it  
• use the feature correctly  
• troubleshoot common issues  

without needing developer assistance.