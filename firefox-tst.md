# tree style tab config

## config

import via TST prefs in `about:addons`

```json
{
  "autoCollapseExpandSubtreeOnAttach": false,
  "autoCollapseExpandSubtreeOnSelect": false,
  "configsVersion": 6,
  "notifiedFeaturesVersion": 3,
  "optionsExpandedGroups": [
    "group-importedConfigsFromLegacy",
    "group-importedTreeStructureFromLegacy"
  ],
  "optionsExpandedSections": [
    "section-appearance",
    "section-advanced",
    "section-debug",
    "section-shortcuts",
    "section-drag",
    "section-treeBehavior",
    "section-newTab",
    "section-contextMenu"
  ],
  "userStyleRules": "/* Show title of unread tabs with red and italic font */\n/*\n.tab.unread .label {\n  color: red !important;\n  font-style: italic !important;\n}\n*/\n\n/* Add private browsing indicator per tab */\n/*\n.tab.private-browsing .label:before {\n  content: \"🕶\";\n}\n*/\n\n:root {\n  --tab-height: 26px !important;\n}\n.tab {\n  height: var(--tab-height) !important;\n}\n",
  "warnOnCloseTabs": false
}
```

## css

```css
:root {
  --tab-height: 26px !important;
  --tab-surface-active: #405779 !important;
  --tab-surface-active-hover: #3c4d65 !important;
  --tab-surface-active: #405779 !important;
  --tab-surface-active-hover: #3c4d65 !important;
  --tabbar-bg: #2d303c !important;
}

.tab {
  height: var(--tab-height) !important;
}

.tab[data-title="New Tab"] .favicon {
    content:url('data:image/png;base64, ... ');
}
```
