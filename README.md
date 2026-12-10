# Navi AI 0.1.0-beta.5

![Navi AI](assets/navi-logo.png)

Explore your career with Navi in Claude web and Claude Desktop. Connect your own Navi account to read your professional profile, continue a saved career assessment, choose career directions and find currently visible Navi jobs. Verified Navi internal operators can also preview candidate evidence for a known company or job ID.

## Connect and use

Install this plugin through Claude, open its Connectors tab, connect Navi at https://mcp.joinnavi.com/mcp and approve only the permissions you need. A Navi account is required; workspace controls may govern availability. No local runtime or API key is required.

Ask naturally: “Continue my saved assessment,” “Help me explore careers,” or “Find real jobs based on my profile.” Read saved progress with navi_read_assessment. Saving answers, revising, requesting reports and resuming use navi_assessment; choices use navi_select_careers. Answers and choices require your input or explicit confirmation. Career guidance and match scores are not verified qualifications or hiring probabilities. Empty job results are reported honestly.

Use Save & continue to save your answer and see the next question in the same assessment view. Saved answers can be expanded and edited. To switch to typed or dictated answers in Claude, choose Continue in Claude chat and approve or send the proposed message if asked. Claude reads your saved session before saving a chat answer.

## Data and preview limits

Navi returns only requested information allowed by your account permissions. Answers, assessment reports and career choices are saved in your Navi account. Candidate previews omit contact information and raw resumes/assessments. The integration does not submit applications, contact candidates, send emails, take payments or save matching runs. Navi uses Google cloud/authentication/storage/model services and a Vercel gateway. It receives tool arguments rather than your full Claude conversation. Content returned to Claude is processed under your Claude account's applicable terms. Revoke Navi access to stop future protected requests; disconnecting alone does not delete saved Navi business data.

This is an early preview. Service failures can require an explicit retry after checking saved progress. If Desktop sign-in expires, connect Navi in Claude web with the same Claude account and reload Desktop. Inline views depend on host support; a text result is also provided. No guarantee is made that stopping a Claude message immediately stops remote processing.

## Support and policies

Support: sharod@joinnavi.com. Website: https://www.joinnavi.com. [Privacy policy](https://www.joinnavi.com/privacy-policy). [Terms of service](https://www.joinnavi.com/terms-of-service).

## License

Plugin configuration, Skills and documentation are MIT licensed; see LICENSE. Navi branding and the logo are excluded and remain reserved; see NOTICE. No backend source, credentials or customer data are included.
