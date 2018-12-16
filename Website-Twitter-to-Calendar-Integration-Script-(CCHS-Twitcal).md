<h1>Website Twitter to Calendar Integration Script (CCHS-Twitcal)</h1>

<div class="level1">
<p>Note: This page documents the old setup. The current setup is similar, but is written in perl, calls the twitter API directly, and fetches events out of the website calendar database. Due to changes in the calendar software used on the website, this solution will need to be re-engineered once new website calendar software is selected (changes in free options have removed iCal feed support from the free version of the website calendar software).</p>

<p>CCHS-Twitcal is the twitter to google calendar integration setup that as developed to tweet event reminders for CCHS.</p>
</div>

<h3>Details</h3>

<div class="level3">
<p>The CCHS-Twitcal shell script posts an event to the @HackMelbourne twitter feed prior to an event. The tweet contains an appropriate header, the date/time of the event, the title of the event from the calendar, and an appropriate footer. The script is run out of cron regularly so that any updates or changes get tweeted without manual intervention.</p>
</div>

<h4>Process</h4>

<div class="level4">
<p>CCHS-Twitcal follows the following steps:</p>

<ol>
	<li class="level1">Checks the calendar and sees if an event is within the check interval. The check interval is defined in minutes.</li>
	<li class="level1 node">If an event is found, it grabs the current agenda for the calendar.
	<ul>
		<li class="level3">The agenda contains the date, which we want in the tweet, whereas reminders do not. This is the only reason we do this.</li>
	</ul>
	</li>
	<li class="level1">We then extract only the top item in the agenda (as it&#39;s the next event, which is what we want to tweet about).</li>
	<li class="level1">Event is then &#39;massaged&#39; by adding a header, a footer, and then removing all excess spaces.</li>
	<li class="level1">The &quot;tweet&quot; is then checked against the previous tweet, to avoid tweeting the same thing more than once.</li>
	<li class="level1">If they&#39;re different, we tweet it.</li>
	<li class="level1">Only once the tweet is successfully sent, do we write the new tweet to disk as the previous tweet, ready for the next run.</li>
</ol>

<p>This basic process is followed twice. Once to check for events coming up soon (ie: event is about to start), and once to check for events in the futher future.</p>
</div>

<h4>Dependencies</h4>

<div class="level4">
<p>CCHS-Twitcal requires the following:</p>

<ul>
	<li class="level1">A Google calendar to read.</li>
	<li class="level1">A Google account to access said calendar.</li>
	<li class="level1">A twitter account to post to.</li>
	<li class="level1 node">gcalcli - <a class="urlextern" href="https://github.com/insanum/gcalcli" rel="nofollow" title="https://github.com/insanum/gcalcli">https://github.com/insanum/gcalcli</a>
	<ul>
		<li class="level3">Written in python, packages exist for Ubuntu but best to use the Pkg Installer for Python (pip) to install.</li>
		<li class="level3">gcalcli needs to be authorised to access the calendar (as per gcalcli docs) in advance.</li>
	</ul>
	</li>
	<li class="level1 node">ttytter - <a class="urlextern" href="http://www.floodgap.com/software/ttytter/" rel="nofollow" title="http://www.floodgap.com/software/ttytter/">http://www.floodgap.com/software/ttytter/</a>
	<ul>
		<li class="level3">Written in perl.</li>
		<li class="level3">ttytter needs to be authorised to access the twitter account (as per ttytter docs) in advance.</li>
	</ul>
	</li>
</ul>
</div>

<h3>Notes</h3>

<div class="level3">&nbsp;</div>

<h4>Cancelling/changing events</h4>

<div class="level4">
<p>If an event has gone out to twitter, and you want to cancel it, I recommend doing the following:</p>

<ol>
	<li class="level1">Change the title of the event and append &quot; - CANCELLED&quot;.</li>
	<li class="level1">Wait for the event to be automatically tweeted with the new title, or manually run to force it to tweet in advance of the normal tweet schedule.</li>
	<li class="level1">If preferred, delete the event from Google calendar, but only AFTER the tweet has gone out.</li>
</ol>

<p>If an event has gone out to twitter, and you want to change it, I recommend doing the following:</p>

<ol>
	<li class="level1">If it&#39;s simply a small change to the start time which still falls in the check interval, simply change the event details, and it will be tweeted with correct details when next run.</li>
	<li class="level1 node">If the event is being changed and will not fall in the check interval, then appending something to the event title to indicate this before changing the event details to the new time will result in a tweet with this information.
	<ul>
		<li class="level3">eg: The 3D printer night is moved from Monday the 6th of October to Thursday the 9th of October. Change the title to &quot;CCHS 3D printer meeting moved to Oct Thu 9th&quot;.</li>
	</ul>
	</li>
	<li class="level1">Wait for the event to be automatically tweeted with the new title, or manually run to force it to tweet in advance of the normal tweet schedule.</li>
	<li class="level1">Move the event to the new date/time, and change the title.</li>
</ol>

<p>Note: Of course, you could just tweet changes manually in either case. However, if you don&#39;t have direct access to the twitter account and the script is scheduled to run regularly (eg: every 30-60 mins), the above should work, as long as you have access to the Google calendar to change it.</p>
</div>

<h4>The Script</h4>

<div class="level4">
<p>The script is fairly parametrised, so that everything is pretty much variables at the top. This should allow someone to modify/reuse the script for a different group/calendar/etc easily. It&#39;s also very well documented. I&#39;ve removed the old version of the script from this page as it has changed quite a bit from the version previously posted. If you update the script, please make sure to keep the documentation within the script up to date (including incrementing the version number).</p>
</div>

<h4>Annoyances</h4>

<div class="level4">
<p>gcalcli cannot read a calendar anonymously, which means you MUST have a google account to access the calendar. This IMO is sub-optimal, but I haven&#39;t found any other tool that could be used to access the calendar from a script easily. Also, gcalcli ties us to Google calendar, instead of something like using ical, which would allow usage of other calendar systems (eg: Event calendars implemented in Wordpress).</p>
</div>

<h4>Events</h4>

<div class="level4">
<p>As we only tweet the nearest event(s), this means that if there are two events that follow one another, only once the first event starts will the new event be available for tweeting. This is by design, so that we don&#39;t confuse, but if you have a lot of events, it may be worth reconsidering how best to communicate these events to your twitter followers.</p>
</div>
