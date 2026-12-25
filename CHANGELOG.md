# Changelog

Notable changes to the Aether CRM plugins, newest first. Dates are commit dates.

## 2026-12-25

- 2026-12-25: `crm_lead` 0.2.0, `crm_deal` 0.2.0: record pickers find a lead or deal by the beginning of any word of its title, best matches first. Needs Aether 0.6.0.
- 2026-12-25: `crm_lead` 0.2.0: fix: converting a lead never found the person or organization already in the directory and made a new one each time. It now takes the person with exactly that email address, and the organization with exactly that name. Fix: converting a lead with both a contact and an organization stopped with "there is nothing to change". The contact now joins the organization, unless they already belong to one.

## 2026-11-05
- Plugin descriptions rewritten in plain language.

## 2026-10-31
- Updated plugin logos, models and pages; new features.

## 2026-10-19
- Seeding of CRM starter data.

## 2026-10-15
- CRM workspace restructured; new features.

## 2026-10-12
- New `crm_sla` and `crm_target` plugins.

## 2026-07-07
- Initial commit.
