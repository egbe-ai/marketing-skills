# Launch the plan in Meta Ads Manager

Give the founder these steps filled in with the plan's values. Ads Manager
changes its labels and layout from time to time: describe what each setting
should end up as, and tell the founder to follow the current screen if a label
differs. Do not change a value from the plan to fit the screen; if a setting
the plan needs is missing, stop and decide it with the founder.

## Before you start

- A Facebook Page for the business and, for Instagram placements, the linked
  Instagram account.
- An ad account in Meta Business settings with a payment method.
- The Meta pixel (a dataset in Events Manager) installed on the site for any
  goal other than link clicks: landing page views need it, and sign-up or
  purchase goals also need the plan's event recorded at least once from a real
  visit. Meta may also ask to verify the website's domain in Business settings
  before it uses web events. Only a Traffic campaign optimised for link clicks
  works without the pixel, and link clicks include accidental taps; decide that
  trade-off with the founder before launch.
- The creative files and the final URLs from the launch package.

## 1. Campaign

1. In Ads Manager choose **Create** and the objective from the plan:
   **Traffic** for visits, **Leads** for enquiries, **Sales** for purchases or
   other website conversions.
2. Name the campaign with the plan's `utm_campaign` value, so platform and
   product reports line up.
3. Declare the plan's `special_ad_category` under **Special ad categories**
   when it is not `none` (credit, employment, housing, social issues,
   elections or politics). Meta then restricts age, gender, location and some
   detailed targeting; if the plan's audience depends on those, stop and
   revise the plan with the founder before building.
4. Turn off options the plan does not use, such as an A/B test.
5. Set a **campaign spending limit** equal to the plan's `media_cap_usd`. It is the
   hard ceiling if nobody checks the stop rules in time.
6. Put the daily budget either on the campaign or on the ad set, as the plan's
   `budget_level` says, never both.

## 2. Ad set

1. Conversion location: **Website**. Performance goal: the plan's
   `optimization_goal` (for example landing page views for Traffic, or the
   pixel event for Sales).
2. Budget and schedule: the plan's daily budget and start date. Leave the end
   date empty unless the plan sets one; the stop rules end the test.
3. Audience: the plan's locations, age range and languages, and the plan's
   interests under detailed targeting (search each one; Meta offers only some
   names, so record the ones actually used in the plan). Turn Advantage+
   audience on or off as the plan says; with it on, Meta treats your audience
   as a suggestion and may reach beyond it.
4. Placements: Advantage+ placements, or the manual list in the plan. Every
   chosen placement needs a creative in a fitting size.

## 3. Ad

1. Identity: the business's Facebook Page and, if used, its Instagram account.
2. Format: single image or single video, as in the plan.
3. Media: upload the plan's files; give each placement group the file made for
   it (square or 4:5 for feeds, 9:16 for Stories and Reels).
4. Text: primary text, headline, description and call-to-action button,
   copied exactly from the plan.
5. Destination: the website URL from the plan. Put the UTM parameters in the
   **URL parameters** field, for example
   `utm_source=meta&utm_medium=paid_social&utm_campaign=<plan id>&utm_content={{ad.name}}`.
   Meta fills `{{ad.name}}` with each ad's name.
6. Name each ad as in the plan, so `utm_content` matches the creative.

## 4. Check before publishing

- Preview every placement: text cut off, faces or product cropped, the wrong
  Page shown.
- Open the final URL from the preview and check it lands on the planned page
  with the UTM parameters intact.
- Compare budget, audience, placements and text against the plan one last time.

## 5. Publish and record

1. Publish only after the founder has approved this exact plan. Meta reviews
   the ads first, often within a day; until then nothing is delivered.
2. Write the campaign, ad set and ad IDs, the publish time and the review
   status into the plan's results section.
3. Check delivery the next day: "In review", "Learning", "Active" and "Not
   delivering" mean different things. If an ad is rejected, read the reason
   and fix the ad or page; do not resubmit unchanged.
4. At each checkpoint, follow "Watch the stop rules" in the skill. To stop,
   switch the campaign off; spend already made stays in the results.
