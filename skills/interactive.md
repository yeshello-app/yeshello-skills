# Skill: Interactive Browser Control

## Browser State

Check what page the user has open:
```
get_browser_state()
```
Returns page type, URL, focus status, and structured React state (fields, theme, activeTab, unsavedChanges, etc).

## Highlight Elements

Scroll to and highlight UI elements with pulsing orange border:
```
highlight_element(selector: "apiKey")
highlight_element(selector: "navForms", click: true)  -- highlight then click
highlight_element(selector: "cardPublish", tooltip: "Click here to publish", position: "bottom")
```

## Guided Tours

Play sequential highlights with tooltips. Supports clicking elements at each step for interactive walkthroughs.

```
highlight_tour(steps: [
  { selector: "tabDisplay", tooltip: "Display tab - theme and colours", click: true },
  { selector: "tabFields", tooltip: "Fields tab - your card content", click: true },
  { selector: "tabSeo", tooltip: "SEO settings", click: true },
  { selector: "tabVcard", tooltip: "Contact info for Save Contact button", click: true }
])
```

Each step scrolls to the element, pulses the border, shows tooltip with step counter (e.g. "Step 2/4"), and clicks if `click: true`. Use `click: true` for tabs, buttons, navigation - the user sees each panel actually open.

```
// Static tour (no clicking, just pointing)
highlight_tour(steps: [
  { selector: "cardEditorTitle", tooltip: "Your card name" },
  { selector: "cardPublish", tooltip: "Click here when ready to go live" }
])
```

## When to Use What

| Scenario | Tool | Why |
|----------|------|-----|
| Walk through tabs, drawers, navigation | `highlight_tour` with `click: true` on steps | One call, clicks each element, user sees panels open |
| Point at static elements | `highlight_tour` without click | One call, highlights only |
| Click a single element | `highlight_element` with `click: true` | Quick, single action |
| Fill an input then highlight next thing | `fill_input` + `highlight_element` | Two separate actions |

## Fill Inputs

Type into form fields remotely:
```
fill_input(selector: "formsSearch", value: "Contact")
fill_input(selector: "cardAiGeneratePrompt", value: "A modern business card for...")
```

## AI Image Generation Workflow

Drive the existing UI to generate images:
```
1. highlight_element("navMedia", click: true)
2. (wait 2s)
3. highlight_element("mediaAiGenerateOpen", click: true)
4. (wait 1s)
5. fill_input("mediaAiGeneratePrompt", "Professional photo of...")
6. highlight_element("mediaAiGenerateButton", tooltip: "Click Generate")
7. Tell user to click Generate
```

## Page Types and URLs

| Page | URL | Key elements |
|------|-----|-------------|
| Dashboard | /dashboard | dashboardOverview, dashboardQuickActions |
| Cards list | /dashboard/cards | cardsSearch, cardsCreateTile, cardsGrid |
| Card builder | /dashboard/builder/{shortId} | cardPublish, tabFields, cardAddField |
| Forms list | /dashboard/forms | formsSearch, formsCreateButton |
| Form builder | /dashboard/forms/{id} | formPublishButton, formAddFieldButton |
| Listings list | /dashboard/listings | listingsCreateButton, listingsSearch |
| Listing builder | /dashboard/listings/builder/{id} | listingPublish, listingAddItem |
| Media library | /dashboard/media | mediaAiGenerateOpen, mediaWebImportOpen |
| AI & API | /dashboard/settings/ai-api | apiKey, mcpConfig |
| Subscription | /dashboard/subscription | subscriptionManageButton |

## All Highlightable Elements

### Sidebar Navigation (all pages)
navDashboard, navCards, navListings, navListingsList, navListingsNew, navServicesBuilder, navMedia, navForms, navFormsList, navFormsNew, navFormsSubmissions, navFormsWebhooks, navTeam, navTeamTemplates, navTeamMembers, navBusinessProfiles, navIntegrations, navAiApi, navBilling, navBillingSubscription, navBillingPackage, navBillingPayments, navSettings, navSettingsProfile, navSettingsPreferences, navSettingsCustomDomain, navSupport, navNotifications

### Dashboard Home
dashboardOverview, dashboardPlanRow, dashboardPlanInfo, dashboardUsageMetrics, dashboardQuickActions, dashboardViewsChart, dashboardDateRange, dashboardContentDonut, dashboardEngagementHeatmap, dashboardContentGrowth

### Cards List
cardsToolbar, cardsSearch, cardsThemeFilter, cardsStatusFilter, cardsPerPage, cardsBulkActions, cardsPagination, cardsGrid, cardsCreateTile, cardsEmptyState, cardsEmptyFilterState

### Card Builder
cardEditorHeader, cardEditorTitle, cardEditorSave, cardPublish, cardPreview, cardEditorPanel, tabDisplay, tabFields, tabCard, tabVcard, tabSeo, cardThemeSelector, cardColorSettings, cardFieldsList, cardAddField, cardSlugSettings, cardSeoSettings, cardAiGenerateTab, cardAiGeneratePrompt, cardAiGenerateFormat, cardAiGenerateButton

### Forms List
formsToolbar, formsSearch, formsStatusFilter, formsSortSelect, formsPerPageSelect, formsSelectAllButton, formsBulkActions, formsCreateButton, formsTable, formsPagination, formsConfirmModal

### Form Builder
formBuilderLayout, formPreviewPanel, formEditorPanel, formFloatingActions, formSaveButton, formPublishButton, formUnpublishButton, formAiChatButton, formOpenPreviewButton, formTabFields, formTabSettings, formTabWebhook, formFieldsTab, formFieldsToolbar, formAddFieldButton, formTemplatesButton, formUseAiButton, formFieldsList, formFieldConfigPanel, formFieldConfig, formAddFieldDrawer, formTemplateDrawer, formAiChatDrawer, formAiImportModal, formSettingsTab, formDetailsSection, formSubmitButtonSection, formSuccessActionSection, formErrorHandlingSection, formWebhookTab, formWebhookConfigSection, formWebhookTestSection, formWebhookTestButton, formWebhookPayloadHeaders

### Listings List
listingsTypeFilter, listingsToolbar, listingsSearch, listingsSort, listingsPerPage, listingsBulkActions, listingsCreateButton, listingsTable, listingsPagination

### Listing Builder
listingEditor, listingHeader, listingTitle, listingSave, listingPublish, listingPreview, listingTabsPanel, listingTabs, listingHeroTab, listingHeroMedia, listingHeroTitle, listingHeroSubtitle, listingWaveTab, listingItemsTab, listingItemsActions, listingServiceItem, listingAddItem, listingBasicInfo, listingTitlePrice, listingDescription, listingMedia, listingVideos, listingFeaturedImage, listingGallery, listingDetails, listingCta, listingCtaType, listingSeoTab, listingSeoMeta, listingSeoOpenGraph, listingSeoIndexing, listingSeoHreflang

### Settings
settingsPublicProfile, settingsHandle, settingsGeneral, settingsForm, settingsNotifications, settingsPrivacy

### AI & API Settings
apiKey, mcpConfig, mcpUrl

### Media Library
mediaAiGenerateOpen, mediaAiGeneratePrompt, mediaAiGenerateFormat, mediaAiGenerateButton, mediaWebImportOpen, mediaWebImportUrl, mediaWebImportButton

### Team
teamStats, teamTemplatesToolbar, teamCreateTemplate, teamTemplatesGrid, teamMembersToolbar, teamMembersSearch, teamMembersTemplateFilter, teamMembersStatusFilter, teamInviteMember, teamMembersList, teamTemplateActions, teamTemplateInviteMember, teamTemplateInfo, teamTemplateTabs

### Billing
subscriptionCurrentPlan, subscriptionBillingStatus, subscriptionManageButton, subscriptionPricing, packagePlanInfo, packageUsageLimits, packageFeatures, packageUpgradeCta, billingCurrentPlan, billingStatus, billingManageButton, billingChangePlanButton, billingHistory, billingPaymentTable, billingSubscriptionHistoryTable

### Custom Domain
customDomainInput, customDomainSave, customDomainStatus, customDomainVerify, customDomainDns, customDomainDangerZone, customDomainDelete

### Other Pages
integrationsSearch, integrationsCards, businessProfilesCreate, businessProfilesList, submissionsSearch, submissionsFilter, submissionsTable, submissionsPagination, webhookLogsSearch, webhookLogsFilter, webhookLogsTable, webhookLogsPagination, profileForm, profilePassword, profileLanguage, profileSave, notificationsList, notificationsMarkRead, supportTickets, supportNewTicket, supportSearch
