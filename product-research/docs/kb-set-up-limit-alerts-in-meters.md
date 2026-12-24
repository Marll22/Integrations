# Set up limit alerts in Meters

- **Source URL:** https://help.fracttal.com/hc/en-us/articles/50998143063693-Set-up-limit-alerts-in-Meters
- **Source Type:** Official Vendor
- **Format:** Zendesk Help Center API
- **Retrieved:** 2026-12-23

---

In the Meters module in Fracttal One, you can define alert thresholds for each meter: maximum and minimum values that indicate when a reading is no longer normal. Each threshold has a preventive and a critical level, and the configuration includes a preview that shows how the thresholds behave before you save them.

Note: Alert thresholds do not apply to accumulator meters. For these meters, the Alert settings section does not appear.

# Open the meter's alert settings

- Open the main menu and click Monitoring > Meters .
Open the main menu and click Monitoring > Meters .

- Open the meter you want to configure.
- In the meter's side menu, click Alert settings .
In the meter's side menu, click Alert settings .

## Define the thresholds

The section is divided into two blocks:

- Upper thresholds (High) : maximum values allowed before generating alerts. Includes High critical and High preventive .
- Lower thresholds (Low) : minimum values allowed before generating alerts. Includes Low preventive and Low critical .
- Turn on the switch for each threshold you want to use. You don't need to turn on all four.
Turn on the switch for each threshold you want to use. You don't need to turn on all four.

- Enter the limit in the Value field for each activated threshold. The field is required: if you leave it blank, you see the message Value is required when the threshold is activated . Also follow the order of the levels: the high critical threshold must be greater than the high preventive threshold, and the low critical threshold must be less than the low preventive threshold. If this condition isn't met, the field is marked in red with the message The high critical threshold must be greater than the high preventive threshold or The low critical threshold must be less than the low preventive threshold , and the Save button remains disabled until you correct the value.
Enter the limit in the Value field for each activated threshold. The field is required: if you leave it blank, you see the message Value is required when the threshold is activated .

Also follow the order of the levels: the high critical threshold must be greater than the high preventive threshold, and the low critical threshold must be less than the low preventive threshold. If this condition isn't met, the field is marked in red with the message The high critical threshold must be greater than the high preventive threshold or The low critical threshold must be less than the low preventive threshold , and the Save button remains disabled until you correct the value.

- Review the Threshold preview . The chart shows each threshold as a line over sample data, which isn't actual readings, and updates as you edit the values.
Review the Threshold preview . The chart shows each threshold as a line over sample data, which isn't actual readings, and updates as you edit the values.

- Click Save .

## Review readings against the thresholds

After saving, open the meter's Dashboard section. The chart shows the actual readings alongside a dotted line for each activated threshold, with the normal range in green, so you can quickly identify which readings fell outside the limits.

# Understand the meter status

Each time you record a reading in the meter's Readings section, Fracttal One compares it with the activated thresholds, and the meter takes one of these statuses, which the Alert statuses legend displays in its corresponding color below the preview:

- Normal : The reading is within the preventive limits.
- Preventive : The reading exceeds the high preventive threshold or falls below the low preventive threshold without reaching the critical level.
- Critical : The reading exceeds the high critical threshold or falls below the low critical threshold.
The status is recalculated with each new reading. If the next reading falls within the limits again, the meter returns to the Normal status.

# Take action when the meter changes status

To generate an action when the meter changes status, create an event in Automator > Events with the Monitoring module, the Meters submodule, and the Meter status change event.