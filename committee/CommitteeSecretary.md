
### Committee Meetings

The secretary is responsible for putting together the agenda, taking minutes, and recording any actions from the meeting. The most recent process is: 

#### Before Meeting

- replace the content in  with the content from [https://github.com/rubyaustralia/committee/wiki/DocsCommitteeMinutesTemplate 🔒](https://github.com/rubyaustralia/committee/wiki/DocsCommitteeMinutesTemplate)
- update the details wherever there is a `#FIXME` before meeting comment (and remove the comment)
- post link in slack and ask people to add reports




***

***

***


# Ruby AU Secretary

This is (an attempt at) a comprehensive document of "howto" be a good Secretary. Over time, there's an expectation that changes in practices, services, technology and legislation will all affect the expected tasks for the Secretary, so this document should be updated by each successive person holding that office.

> :information_source: **Note** <br>Since a Secretary can be elected without any former experience with the Ruby AU committee, **committee experience is not assumed in this document**.

If you already have held a different role on the committee immediately prior to taking on the Secretary role, some of these instructions will be redundant, but hopefully it shouldn't be too difficult to discern the relevant from the redundant.

## Getting Started 
Much of the following assumes that, as a new Secretary, you have taken on that role at the Annual General Meeting (AGM) - that meeting is when a new Secretary is usually elected. In that case, your immediate tasks consist of getting access to a number of IT services, registering with Consumer Affairs Victoria (CAV), and lodging the Ruby AU Annual Report within 1 month of the AGM.

Once that legal obligation is complete, next is getting comfortable with the regular tasks - coordinating committee meetings (meeting reminders, setting agendas, recording and writing minutes), making sure Ruby AU is in compliance with our legal obligations, `#TODO` etc. After that point, you can then start looking at areas where you feel you can make a contribution to improvements.

The following tasks are in order of priority - start at the top and work your way through; if you encounter any blocking tasks, you _may_ be able to move onto the next task with caution. (To get assistance, it's recommended that you mention the blocking issue in #committee on Slack, and ask for help resolving the matter.)

> :warning: **Warning**<br> <!-- FIXME: GitHub Wiki (≠Github Flavored Markdown, there are "weird edge cases" where GFM isn't supported in GH wikis) may or may not have native admonitions like [!WARNING] by the time this mardis read; use emoji in blockquote as a workaround -->
Reminder: As Secretary, you will be given administrative access to a number of sources of sensitive information. A gentle nudge that as is usual with administrative privileges, _"with great power comes great responsibility"_.

### GitHub
* Expectation is that if you're reading this, you've already been promoted to the "Ruby Australia Committee" team.
* In GitHub terminology, you'll likely now have "maintainer" level access to all resources (repos, issues, projects etc.) under the github.com/rubyaustralia umbrella organisation.
* #TODO: If/when you are comfortable performing administration on GitHub, you should be granted admin access; #TODO: adding new committee members to Committee Team [https://github.com/orgs/rubyaustralia/teams 🔒]

### Slack
* [Aside: If you somehow have managed to become Secretary while not yet having an account on the Ruby AU Slack, you should arrange an account as a matter of urgency; sign up here: [https://www.ruby.org.au/slack &nearr;](https://www.ruby.org.au/slack) ]
* You'll need someone to give you access to the #committee channel - 
* Other channels may also be relevant and will depend on what portfolio you become responsible for.
* (For long-time Slack users) As Secretary, you may be invited to take on a "Workspace Admin" role. If you accept, you will be added to the #admins channel.
  * Recommendation: as a new admin, before taking any irreversible admin action (deleting posts, deleting accounts, changing settings from the admin web interface, etc.), it's advisable to consult with other admins first via the #admins channel

### Consumer Affairs Victoria
* Sign up here: [https://www.consumer.vic.gov.au/mycav/sign-in &nearr;](https://www.consumer.vic.gov.au/mycav/sign-in)
* Note: you **have** to use your own name & email, and **not** sign up with the secretary@ruby.org.au account - so you don't need to wait for access to that account
* Choose your email carefully; there's no easy way to change your email afterwards!
* Using a personal email address should be fine; using it to access to CAV is infrequent
* Recommendation: save your CAV password info somewhere that's *not* the Secretary Vault in 1Password (which is one reason why you're doing this _before_ setting up 1Password)
* Go to the "Link to an organisation": [https://www.consumer.vic.gov.au/mycav/link-organisation &nearr;](https://www.consumer.vic.gov.au/mycav/link-organisation)
* Search for "Ruby Australia", and click "Search for your Association"
* myCAV site should return a result "RUBY AUSTRALIA INC A0056643H"
* Click on "Link to RUBY AUSTRALIA INC" to confirm yourself as the new Secretary
* `#TODO`: forgot to make notes of what security measures are in place to stop _anyone_ from doing this
* Once complete, go back to the myCAV Dashboard
* It should now list "RUBY AUSTRALIA INC" as part of your myCAV profile, and probably indicate that you have an option to lodge an annual statement
* You'll need to lodge an [[Annual Statement]] within 1 month of the AGM - myCAV is where you'll need to lodge that statement
* You also should take time to check whether the Ruby AU [[Delegates|CAVDelegates]] in CAV's records need to be updated; delegate changes should also be minuted in committee (just like changes of other officeholders at a general meeting)

### AGM Minutes
* If you took the minutes at the AGM; write them up
* If someone else took the minutes, ask them for a completion timeframe, and/or if they need your assistance
* Once complete, notify the President
* Our banking is currently done with CommBank
* The President will visit a CommBank branch with a copy of the complete minutes for the AGM, so they can commence the KYC process [TODO: FYI ref President's HowTo notes with KYC anchor link]

### Banking - Identity Check
* #TODO: More details TBA
* From [NW]:
> Apparently the KYC legislation now requires the Secretary to complete an identity check as part of the anti fraud and terrorism protections.
* KYC is "Know Your customer"
* If the Secretary is also new:
  * Once the President has visited a CommBank branch with the AGM Minutes and is sorted, they will need to physically attend a CommBank branch in their own location, along with necessary form(s) of identity documents [TODO: link to CommBank site KYC acceptable kinds of ID]

### Annual Statement
  * #TODO: Ensure that you have contacted both the President and Treasurer - a brief message about the Annual Statement requirement, what you need from each of them respectively, of your intent to file _before_ the due filing date, etc
  
### Access to IT Services
* Identify person with admin access to our IT services aka `admin` (likely the President, but there could be a potential delay if there's a new President elected at same time as new Secretary)
* 1Password Access (#TODO: Move these instructions to the [[1Password]] page; they're applicable to all, not just secretary)
  * Install 1Password app on your machine (if you don't already use it)
  * Start up 1Password; sign up with the email you expect to use for Ruby AU activity eg. `jsmith@example.com`
  * Recommend: don't use your work email for this - it will be a PITA if you need to change your Ruby AU id and access just because you decide/need to change jobs...
  * Recommend: At this point, recommend considering using browser profiles if you aren't already doing so - keeping all your RubyAU site+workflows in the same profile will make your life simpler
  * In 1Password, go to `1Password > Settings > Browser > Connect with 1Password in the browser`
  * Also use the "Get 1Password for your browser" link to install the 1Password browser extension.
  * Contact admin person and request access to the Secretary Vault in 1Password; give them the email account that you used to set up 1Password.
* Secretary Email
  * The email account you'll be using from day-to-day is secretary@ruby.org.au
  * This is a Gmail account, since we have a (free) Google Workspace for Nonprofits instance
  * For now, focus on getting access to the Secretary email (broader admin access to the Google Workspace admin interface will come later and isn't urgent)
  * While you can just use Gmail in a browser, recommend you consider using a desktop-based mail client for Secretary email
    * If you already have an email client of choice (MUA), using a different client is not a bad idea - while most browsers have adopted the concept of "profiles", few mail clients offer the same functionality. So consider using either a different mail client, or one that supports user profiles (eg. [Thunderbird &nearr;](https://support.mozilla.org/en-US/kb/using-multiple-profiles)).
    * When using Gmail with a MUA client app, you'll be accessing Gmail via the IMAP protocol.
  * You may also consider setting up some sort of notification app for when you have new mail in the Secretary account - this might be native to your email MUA, but if you don't have that app always open, a notification tool can be useful.

(No particular order yet)
* Connecting Up
  * This is a service that provides access to `discounted IT products and services for non-for-profits`
  * We already have an account with them; details in 1Password
  * Sign in: [https://www.connectingup.org/user/login &nearr;](https://www.connectingup.org/user/login)
  * Check if the "User Details" need to be updated (at present, the full name is "Secretary Ruby Australia", but might need to change that if they want a real name associated with the account).


Several sections from here where you could pull inspiration: [https://wiki.ucc.asn.au/HowToCommittee/Secretary#Scripts &nearr;](https://wiki.ucc.asn.au/HowToCommittee/Secretary#Scripts)


#### WIP content
After Meeting

# record minutes
- Add a new link to [https://github.com/rubyaustralia/committee/wiki/DocsCommitteeMinutesList 🔒](https://github.com/rubyaustralia/committee/wiki/DocsCommitteeMinutesList)
- click on the link to create a new document
- Copy the content from [https://github.com/rubyaustralia/committee/wiki/CommitteeAgenda 🔒](https://github.com/rubyaustralia/committee/wiki/CommitteeAgenda) into the new document
- make updates to the content wherever there is a `#FIXME` after meeting comments (and remove the comments)
- Add action items to [https://github.com/rubyaustralia/committee/issues/179 &nearr;](https://github.com/rubyaustralia/committee/issues/179)


Before Meeting

- replace the content in  with the content from [https://github.com/rubyaustralia/committee/wiki/DocsCommitteeMinutesTemplate 🔒](https://github.com/rubyaustralia/committee/wiki/DocsCommitteeMinutesTemplate)
- update the details wherever there is a `#FIXME` before meeting comment (and remove the comment)
- post link in slack and ask people to add reports
