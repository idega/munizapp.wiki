|\3. *API* |\2. *Parameters* |
| Method | URI (every URI starts with */mobile/munizapp*) | Explanation |Type | Name |
| POST | /issues | Creates issue | Header | municipalityId |
|\3. | Header | userId |
| PUT | /issues/{issueId} | Updates issue | Header | municipalityId |
|\3. | Header | userId |
|\3. | Path | issueId |
| DELETE | /issues/{issueId} | Deletes single issue | Header | municipalityId |
|\3. | Header | userId |
|\3. | Path | issueId |
| DELETE | /issues/?id=1&id=2&id=3... | Deletes issues by provided IDs | Header | municipalityId |
|\3. | Header | userId |
|\3. | Query | id (supports multiple) |
| GET | /issues/{issueId} | Gets single issue | Header | municipalityId |
|\3. | Header | userId |
|\3. | Path | issueId |
| GET | /issues?filterParams... | Gets issues by filter (radius, popular, user) | Header | municipalityId |
|\3. | Header | userId |
|\3. | Query | filter |
|\3. | Query | latitude |
|\3. | Query | longitude |
|\3. | Query | radius |
|\3. | Query | offset |
|\3. | Query | maxCount |
| POST | /issues/{issueId}/attach/image | Attaches image to the issue | Header | municipalityId |
|\3. | Path | issueId |
|\3. | Query | attachmentType |
|\3. | Query | thumbnailHeight |
|\3. | Query | thumbnailWidth |
|\3. | Query | optimizedHeight |
|\3. | Query | optimizedWidth |
| POST | /issues/{issueId}/attach/video | Attaches video to the issue | Header | municipalityId |
|\3. | Path | issueId |
|\3. | Query | attachmentType |
|\3. | Query | thumbnailHeight |
|\3. | Query | thumbnailWidth |
|\3. | Query | optimizedHeight |
|\3. | Query | optimizedWidth |
| POST | /issues/{issueId}/vote | Vote on issue or take it back (vote) | Header | municipalityId |
|\3. | Header | userId |
|\3. | Path | issueId |
| POST | /issues/{issueId}/comment | Comment on issue | Header | municipalityId |
|\3. | Header | userId |
|\3. | Path | issueId |
| POST | /issues/subscribe | Subscribe to the notifications about changes on the reported issue(s) in any municipality | Header | municipalityId |
|\3. | Header | userId |
| GET | /issues/subscribe | Verifies if user is subcribed for the notifications | Header | municipalityId |
|\3. | Header | userId |
| GET | /brands | Get municipality brands | - | - |
| GET | /brands/{municipalityId} | Get a specific brand information | Path | municipalityId |
| POST | /brands | Creates brand information | - | - |
| PUT | /brands/{municipalityId} | Update specific brand information | Path | municipalityId |