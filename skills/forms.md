# Skill: Forms

## What is a form?

A lead capture form that opens as a modal popup on the user's card or service listing. When a visitor fills it in and submits, the data is delivered via webhook to the user's CRM, Zapier, Make, Slack, email, or any endpoint. 

Forms are linked to cards via `form-button` fields or to individual services via CTA buttons (`ctaType: "form"`, `ctaValue: "formShortId"`).

## Building quality forms

A form should match the business, the service, and the user's intent - not be a generic "Name + Email + Message" every time. Consider:

- **What is the business?** A plumber needs "address" and "describe the problem". A photographer needs "event date" and "number of guests". A consultant needs "company size" and "budget range".
- **What action is the visitor taking?** A quote request needs different fields than a booking enquiry or a general contact form.
- **Which service is the form for?** If the form is a CTA on a specific service item, tailor the fields to that service. A "Website Design" service form might ask about pages, timeline, and existing site URL.
- **Keep it short.** 3-6 fields is ideal. Every extra field reduces conversions. Only ask what's needed to qualify the lead and respond.
- **Use select/radio for structured choices.** "What's your budget?" as a select dropdown with ranges is better than a text field. It qualifies leads and reduces friction. Keep option labels short (2-4 words) - this renders on mobile screens.
- **Label clearly.** "Tell us about your project" is better than "Message". "When do you need this?" is better than "Timeline".
- **Help text guides.** Use `helpText` to clarify what you're asking: "Include your postcode so we can check coverage" or "Approximate budget helps us recommend the right package".

## Live editing

Form changes appear live in the builder. When the form is linked to a card or listing, the form-button CTA reflects the form's current state.

## Create and Configure a Form

```
1. create_form(name: "Contact Form")
2. get_form_schema(id: "formShortId")  -- learn the config structure
3. update_form(id: "formShortId", config: {
     fields: [
       { id: "field-name", type: "text", label: "Name", required: true, order: 0, helpText: "" },
       { id: "field-email", type: "email", label: "Email", required: true, order: 1, helpText: "" }
     ],
     webhook: { url: "https://your-webhook.com", method: "POST" },
     submitText: "Send",
     onSubmit: { success: { type: "message", message: "Thanks!" }, error: { message: "Error" } }
   })
4. publish_form(id: "formShortId")
```

## Form Field Types

- **text**: single line input. Optional: minLength, maxLength (max 1000)
- **email**: email with validation
- **phone**: phone number
- **textarea**: multi-line. Optional: rows (2-10), minLength, maxLength (max 5000)
- **select**: dropdown. Required: options [{value, label}] (1-50 items)
- **checkbox**: single true/false
- **radio**: radio group. Required: options [{value, label}] (2-20 items)

## Field ID Format

Use `field-{name}` format: `field-name`, `field-email`, `field-message`. The backend accepts any string ID.

## Required Field Properties

Every form field MUST have: `id`, `type`, `label`, `required`, `order` (0-based integer), `helpText` (use `""` if empty). Missing `helpText` or `order` may cause rendering issues.

## Link Form to Card

In a full build, create and publish the form before linking it to the card or listing. Use the returned shortId in the card's `form-button` field or in a service item's CTA (`ctaType: "form"`, `ctaValue: "formShortId"`).

After publishing a form, add a form-button field to the card:
```
add_card_field(id: "cardId", type: "form-button", zoneId: "fields", data: {
  formShortId: "FORM_SHORT_ID",
  label: "Contact Us",
  modalTitle: "Get in Touch"
})
```

## View Submissions

```
list_submissions(formId: "formShortId")
get_submission(id: "submissionId")
```

## Webhooks

```
list_webhooks(formId: "formShortId")
resend_webhook(id: "webhookLogId")
```

## Other Operations

```
duplicate_form(id: "formShortId")
delete_form(id: "formShortId")
list_forms()
get_form(id: "formShortId")
```

## Complete Example: Build a Form for a Web Design Service

```
# One-shot build with publish
build_form(
  name: "Website Project Enquiry",
  config: {
    fields: [
      { id: "field-name", type: "text", label: "Your Name", required: true, order: 0, helpText: "" },
      { id: "field-email", type: "email", label: "Email Address", required: true, order: 1, helpText: "We'll send the quote here" },
      { id: "field-phone", type: "phone", label: "Phone (optional)", required: false, order: 2, helpText: "" },
      { id: "field-service", type: "select", label: "What do you need?", required: true, order: 3, helpText: "",
        options: [
          { value: "new-website", label: "New website from scratch" },
          { value: "redesign", label: "Redesign existing site" },
          { value: "landing-page", label: "Landing page" },
          { value: "ecommerce", label: "E-commerce store" }
        ]
      },
      { id: "field-budget", type: "radio", label: "Budget range", required: false, order: 4, helpText: "Helps us recommend the right package",
        options: [
          { value: "under-2k", label: "Under $2,000" },
          { value: "2k-5k", label: "$2,000 - $5,000" },
          { value: "5k-10k", label: "$5,000 - $10,000" },
          { value: "over-10k", label: "$10,000+" }
        ]
      },
      { id: "field-details", type: "textarea", label: "Tell us about your project", required: false, order: 5, helpText: "Pages needed, timeline, inspiration sites", rows: 4, maxLength: 2000 }
    ],
    submitText: "Request a Quote",
    onSubmit: {
      success: { type: "message", message: "Thanks! We'll get back to you within 24 hours." },
      error: { message: "Something went wrong. Please try again or email us directly." }
    }
  },
  publish: true
)
-- returns shortId, then use in card:
add_card_field(id: "cardId", type: "form-button", zoneId: "fields", data: {
  formShortId: "returnedShortId", label: "Get a Quote", modalTitle: "Website Project Enquiry"
})
```
