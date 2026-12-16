# SORN selling route finder (prototype)

An interactive quiz for the Scrap Car Comparison article [Selling a SORN Vehicle](https://www.scrapcarcomparison.co.uk/blog/selling-a-sorn-vehicle/). It asks five questions about the car and recommends the best way to sell it, with reasons, next steps and a quote form.

**Try it:** https://bethmmmm.github.io/sorn-selling-route-finder/

## How it works

- Everything is in `index.html`: plain HTML, CSS and JavaScript, no dependencies or build step.
- Each answer adds or removes points for five routes (scrap or salvage, tax and insure first, online buyer, dealer or part exchange, private sale). The highest total is recommended and the runner-up is shown as an alternative.
- All weightings live in the `Q` array; the table under the tool shows them.
- The quote form is a placeholder and doesn't submit anywhere.

## To build for production

- Embed in WordPress as a Custom HTML block or small plugin.
- Connect the quote form to the existing reg and postcode lookup, passing the recommended route.
- Track `quiz_start`, `question_answered`, `result_shown` and `quote_submit` in GA4.
- Check all legal wording (MOT, tax and driving rules) against gov.uk before launch.
