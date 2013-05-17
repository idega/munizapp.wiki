| Nr. | HTTP method | URI (starts with */municipality*) | Explanation | Type | Name | Request | Response |
|-|-----------------|-----------------------------|-----|-------------|------|------|---------|----------|
| 1 | POST | /issues | Create issue | Header | municipalityId | "Create":https://raw.github.com/idega/munizapp/master/resources/1_create_issue.txt | "Result":https://raw.github.com/idega/munizapp/master/resources/response/1_create_issue.json |
|\4. | Header | userId | | |
| 2 | PUT | /issues/{issueId}/confirm | Municipality's backend must call this WS to let our system know issue's data was received. Otherwise ePlatform will continue sending issue's data to Municipality | Header | municipalityId | None | "Result":https://raw.github.com/idega/munizapp/master/resources/response/2_confirm_issue.json (issueId) |
|\4. | Path | issueId | | |
| 3 | POST | /issues/{issueId}/register | Municipality accepts issue as valid or rejects as invalid. If issue is marked as invalid (<pre><code>"spam":true</code></pre>), then process flow ends. This WS can be submitted only once. If issue was accepted it's properties can be changed by calling WS nr. 17 | Path | municipalityId | "JSON":https://raw.github.com/idega/munizapp/master/resources/mun_10_register_issue.txt | "Result":https://raw.github.com/idega/munizapp/master/resources/response/2_confirm_issue.json (issueId) |
|\4. | Path | issueId | | |
| 4 | GET | /issues/{issueId} | Get single issue | Header | municipalityId | None | "Result":https://raw.github.com/idega/munizapp/master/resources/response/4_get_issue.json |
|\4. | Header | userId | | |
|\4. | Path | issueId | | |
| 5 | GET | /issues?filterParams... | Get issues by filter | Header | municipalityId | None | "Result":https://raw.github.com/idega/munizapp/master/resources/response/5_get_issues.json |
|\4. | Header | userId | | |
|\4. | Query | _*filter*_: allowed values: *radius*, *popular*, *recent*, *user* | | |
|\4. | Query | latitude | | |
|\4. | Query | longitude | | |
|\4. | Query | radius | | |
|\3. | Query | offset | | |
|\3. | Query | maxCount | | |
| 6 | DELETE | /issues/{issueId} | Delete single issue | Header | municipalityId | None | Message: success or failure |
|\4. | Header | userId | | |
|\4. | Path | issueId | | |
| 7 | DELETE | /issues/?id=1&id=2&id=3... | Delete issues by provided IDs | Header | municipalityId | None | Message: success or failure |
|\4. | Header | userId | | |
|\4. | Query | id (supports multiple) | | |
| 8 | PUT | /issues/{issueId} | Update from Municipality about issue's status. Can be called unlimited amount of times. Note that if <pre><code>"status":"finished"</code></pre> or <pre><code>"status":"rejected"</code></pre>, process flow ends | Header | municipalityId | "JSON":https://raw.github.com/idega/munizapp/master/resources/mun_2_write_reply_on_issue.txt |
|\4. | Path | issueId | | |
| 9 | POST | /issues/{issueId}/close | Finishes process flow: it means issue either was fixed (<pre><code>"status":"finished"</code></pre>) or Municipality refused to fix it (i.e. put on hold) (<pre><code>"status":"rejected"</code></pre>) | Header | municipalityId | "JSON":https://raw.github.com/idega/munizapp/master/resources/mun_14_close_issue.txt |
|\4. | Path | issueId | | |
| 10 | POST | /brands | Create brand information | - | - | "JSON":https://raw.github.com/idega/munizapp/master/resources/mun_11_create_band.txt |
| 11 | PUT | /brands/{municipalityId} | Update specific brand information | Header | Accept-Language | "JSON":https://raw.github.com/idega/munizapp/master/resources/mun_12_edit_band.txt |
|\4. | Path | municipalityId | | |
| 12 | POST | /issues/{issueId}/attach/image | Attach image to the issue | Header | municipalityId | Image raw data (bytes) must be sent as multi part data with “application/octet-stream” content type |
|\4. | Path | issueId | | |
|\4. | Query | attachmentType | | |
| 13 | POST | /issues/{issueId}/attach/video | Attach video to the issue | Header | municipalityId | Video raw data (bytes) must be sent as multi part data with “application/octet-stream” content type |
|\4. | Header | userId | | |
|\4. | Path | issueId | | |
|\4. | Query | attachmentType | | |
| 14 | POST | /issues/{issueId}/vote | *NOT AVAILABLE FOR MUNICIPALITIES* Vote on issue or take it back (vote) | Header | municipalityId | "JSON":https://raw.github.com/idega/munizapp/master/resources/8_vote_on_issue.txt |
|\4. | Header | userId | | |
|\4. | Path | issueId | | |
| 15 | POST | /issues/{issueId}/comment | *NOT AVAILABLE FOR MUNICIPALITIES* Comment on issue | Header | municipalityId | "JSON":https://raw.github.com/idega/munizapp/master/resources/9_comment_on_issue.txt |
|\4. | Header | userId | | |
|\4. | Path | issueId | | |
| 16 | POST | /issues/{issueId}/properties | Change issue's properties (private, spam, comment). Can be called unlimited amount of times | Header | municipalityId | "JSON":https://raw.github.com/idega/munizapp/master/resources/mun_16_change_issue_properties.json |
|\4. | Path | issueId | | |
| 17 | POST | /issues/{issueId}/attach/document | Attach document to the issue. Can be called unlimited amount of times | Header | municipalityId | File's raw data (bytes) must be sent as multi part data with “application/octet-stream” content type |
|\4. | Path | issueId | | |
|\4. | Query | _*name*_ - name of a file, i.e. "Document.pdf" | | |
|\4. | Query | _*stage*_: allowed values: "*verify*" (attaches document to the issue's verification stage) or "*update*" (attaches document to the stage when issue is being fixed) | | |