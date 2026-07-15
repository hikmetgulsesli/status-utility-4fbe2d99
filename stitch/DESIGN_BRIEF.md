# SETFARM_STITCH_V3_GENERATION_CONTRACT

contract_schema: setfarm.design-generation-targets.v1
product_spec_hash: 466796a4f64036a63203d12eaca3ac16d13bbb1f1d6db6b5582962f9c26ddc08
stage_id: all-targets-preview
Generate exactly 1 screens and no others in this response.
Target device type: DESKTOP.
All visible user-facing text must be in en.

## EXACT_SCREEN_TARGETS
SCREEN_TARGET_1:
- target_ref: TARGET_STATUS_PAGE
- surface_ref: SURF_STATUS_PAGE
- exact_screen_title: Status Page - Status Utility
- surface_kind: page
- exact_actions:
  - action_ref: ACT_REFRESH_CLICK
    visible_intent: Refresh Status
    exact_action_attribute: data-action="ACT_REFRESH_CLICK"
    exact_input_mappings: none
    exact_observable_selectors: [{"observableRef":"OBS_REFRESH_BUTTON_ENABLED","selector":{"actionRef":"ACT_REFRESH_CLICK","kind":"control"}},{"observableRef":"OBS_REFRESH_BUTTON_VISIBLE","selector":{"actionRef":"ACT_REFRESH_CLICK","kind":"control"}},{"observableRef":"OBS_REFRESH_PERSIST_RELOAD","selector":{"kind":"accessibility","name":"Status value","role":"status","surfaceRef":"SURF_STATUS_PAGE"}},{"observableRef":"OBS_REFRESH_ROUTE_STAYS","selector":{"kind":"surface","surfaceRef":"SURF_STATUS_PAGE"}},{"observableRef":"OBS_REFRESH_TEXT_AFTER","selector":{"kind":"surface","surfaceRef":"SURF_STATUS_PAGE"}},{"observableRef":"OBS_REFRESH_VALUE_AFTER","selector":{"kind":"accessibility","name":"Status value","role":"status","surfaceRef":"SURF_STATUS_PAGE"}}]

## MACHINE_READABLE_COMPLETENESS_RULES
- The returned screen title must equal exact_screen_title byte-for-byte. Do not abbreviate, translate, normalize, decorate, or rename it.
- Return exactly one screen for each SCREEN_TARGET and no style-guide, assistant, summary, moodboard, PRD, or extra canvas.
- For every exact_actions entry, render exactly one actionable HTML element and preserve the exact data-action="ACT_*" attribute on that same button, link, or input element.
- Do not put ACT_* only in prose, labels, nearby wrappers, comments, scripts, or a different DOM element; the actionable element itself owns data-action.
- For every exact_input_mappings entry, exactly one value-providing element must preserve data-action-input="ACT_*.field". A checkbox/action element may carry both data-action and data-action-input when it supplies its own value.
- For every exact_observable_selectors entry, preserve the exact selector contract: control selectors bind the same data-action element, surface selectors require one wrapper with data-surface-id equal to the exact SURF_* ref, and accessibility selectors require the exact role and accessible name on one element.
- Do not emit any button, link, input, textarea, select, checkbox, tab, menu item, or other actionable control that is not declared by exact_actions or exact_input_mappings.
- Disabled-looking, placeholder, icon-only, overflow, breadcrumb, navigation, and decorative controls are still controls and are forbidden unless declared above.
- Custom data-action and data-action-input attributes are contractual source, not visual copy. Preserve their exact case and spelling in exported HTML.

## PRODUCT_SCOPE
Product: Status Utility
Goals: Show 'Status refreshed' text with value 'refreshed' on the /status page after the user clicks Refresh. | Persist the refreshed application status to local storage so the same text and value appear after a page reload. | Keep the Refresh button visible and enabled after activation and keep the user on /status.
Do not invent product behavior outside the typed targets above.