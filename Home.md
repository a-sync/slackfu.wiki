## Slack API tokens
The [files.upload](https://api.slack.com/methods/files.upload) API method used by this script requires an access token.  
![image](https://user-images.githubusercontent.com/14183614/34645850-5e84d792-f358-11e7-80e0-22966203cdcf.png)

**There are two very simple ways to obtain a token:**
 * [create a legacy token](https://api.slack.com/custom-integrations/legacy-tokens/) for testing and development
 * [create a bot user](https://my.slack.com/services/new/bot) and use it's token:
    ![image](https://user-images.githubusercontent.com/14183614/34645926-8a6a812a-f35a-11e7-9377-cc4aeefdc02e.png)

More details about how to create OAuth 2.0 tokens can be found in the Slack API documentation here: https://api.slack.com/docs/oauth

## Recipient option (-r) format
Comma-separated list of channel names or IDs where the file will be shared.

**Slack's channel-like IDs**:  
`U` - User / member ID (message via slackbot IM) eg. U12345678  
`D` - Direct Message (IM, MPDM(Multi-Party Direct Message)) eg. D12345678  
`C` - Channel (Public) eg. C12345678  
`G` - Group (Private Channel) eg. G12345678

![recipient-types](https://user-images.githubusercontent.com/14183614/34314963-3f4b2de8-e77a-11e7-8c90-4bd750d37c25.jpg)

## Config script to set option defaults (run from slackfu root)
```bash
read -p "Enter authentication token: " TMPVAR && sed -i "3s|.*|SLACK_AUTH_TOKEN=\"$TMPVAR\"|" slackfu
read -p "Enter recipients: " TMPVAR && sed -i "4s|.*|RECIPIENTS=\"$TMPVAR\"|" slackfu
read -p "Enter file name: " TMPVAR && sed -i "5s|.*|FILENAME=\"$TMPVAR\"|" slackfu
read -p "Enter title: " TMPVAR && sed -i "6s|.*|TITLE=\"$TMPVAR\"|" slackfu
read -p "Enter footer: " TMPVAR && sed -i "7s|.*|FOOTER=\"$TMPVAR\"|" slackfu
```
