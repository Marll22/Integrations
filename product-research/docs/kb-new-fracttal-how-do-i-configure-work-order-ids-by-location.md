# [New Fracttal] How do I configure work order IDs by location?

- **Source URL:** https://help.fracttal.com/hc/en-us/articles/50001506325517--New-Fracttal-How-do-I-configure-work-order-IDs-by-location
- **Source Type:** Official Vendor
- **Format:** Zendesk Help Center API
- **Retrieved:** 2026-12-23

---

Each New Fracttal work order has an ID made up of a Prefix , a numeric Sequence , and, optionally, a Suffix ; for example, WO1164 . In the Work order ID tab, you define a Global configuration (default) for the entire account and, if needed, custom configurations for specific locations. This way, work orders for each plant, site, or customer can have their own numbering, such as AUPI-3-IA , making it easier to identify where each one comes from.

Note: Location-based configurations take priority over the global configuration.

## Where do I configure work order IDs?

- Click your avatar in the upper-right corner, and then click Settings .
- In the sections panel on the left, click Modules .
- Under Type , select Work Orders .
Under Type , select Work Orders .

- Click the Work order ID tab. The tab has two sections: Global configuration (default): the Prefix , Sequence , and Suffix used by work orders for locations that do not have a custom configuration. Work order ID by location: the list of locations with custom configurations. For each one, the Prefix , Sequence , Suffix , WO Format , and a Preview of the generated ID are shown.
Click the Work order ID tab.

The tab has two sections:

- Global configuration (default): the Prefix , Sequence , and Suffix used by work orders for locations that do not have a custom configuration.
- Work order ID by location: the list of locations with custom configurations. For each one, the Prefix , Sequence , Suffix , WO Format , and a Preview of the generated ID are shown.

## Add a location-based configuration

- Under Work order ID by location , click Add location-based configuration .
- In the window that opens, search for the location using the search bar or browse the tree, and click the location.
- In the confirmation window, review the Prefix . New Fracttal suggests one based on the location name; you can change it.
- If you want, enter a Suffix .
- Under WO Format , leave None or select one of the WO formats available in your account.
- Click Add .
The location appears in the list with the sequence set to 1 and the ID preview; for example, AUPI-1-IA .

## Edit a location-based configuration

- Click the pencil icon for the location. The fields in the row become editable.
- Change the Prefix , Suffix , or WO Format . To change the Sequence , use the − and + buttons. The Preview updates as you edit.
Change the Prefix , Suffix , or WO Format . To change the Sequence , use the − and + buttons.

The Preview updates as you edit.

- Click the confirmation icon (✓) to save, or X to cancel.

## How does this appear in work orders?

When you generate a work order for an asset that belongs to a location with a custom configuration, the order receives the ID from that configuration. In the example, a work order generated for equipment at the configured location receives the ID AUPI-3-IA , while work orders for other locations continue to use the global configuration ( WO1164 ).