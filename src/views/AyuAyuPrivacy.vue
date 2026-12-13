<script setup>
import LegalPage from '@/components/LegalPage.vue'

const sections = [
  { id: 'collect', title: 'What we collect' },
  { id: 'use', title: 'How we use it' },
  { id: 'share', title: 'Who we share it with' },
  { id: 'retention', title: 'How long we keep it' },
  { id: 'rights', title: 'Your rights' },
  { id: 'security', title: 'Security' },
  { id: 'children', title: 'Children' },
  { id: 'changes', title: 'Changes to this policy' },
]
</script>

<template>
  <LegalPage product="Ayuayu" title="Privacy Policy" updated="December 13, 2026" :sections="sections" v-slot="{ number }">
    <p class="lead">Ayuayu (“the bot”, “we”) is a social bot for Fluxer, with GIF actions, love scores, marriage, profiles, birthdays and picture commands. It is run by Lymdun as a personal, non-commercial project. This policy explains what data the bot collects, why, how long it is kept, and how you can have it deleted.</p>
    <p>Commands below use the default prefix <code>a!</code>; a server can choose another one. Questions or requests: email <a href="mailto:contact@lymdun.moe">contact@lymdun.moe</a>.</p>

    <section id="collect" aria-labelledby="collect-title">
      <h2 id="collect-title"><span class="mono">{{ number('collect') }}</span> What we collect</h2>

      <h3>When you use the bot</h3>
      <p>The bot saves this in its database:</p>
      <ul>
        <li>your Fluxer user ID, the date you first used a command and the date you last used one (updated at most once a day);</li>
        <li>how many times you used each GIF action on each person, and when you last did, for counters such as “12 times”;</li>
        <li>pairs tested with <code>lovecalc</code> or <code>ship</code> in a server, with both people’s display names at the time and their score, for that month’s <code>top ship</code> board;</li>
        <li>your marriage, if you have one: both user IDs, the wedding date and the server where it happened;</li>
        <li>marriage proposals waiting for an answer: both user IDs and display names, and the server, channel and message of the proposal;</li>
        <li>what you choose to set: your bio, and your birthday (day and month, and the year if you give it).</li>
      </ul>
      <p>For each server, the bot also saves the prefix, language and birthday channel that its admins set, and which birthday wishes it has posted there, so that none is posted twice.</p>
      <p>If you never use a command, the bot stores nothing about you, unless someone else uses a command on you: for example, a GIF action counter, a <code>ship</code> with you in it, or a proposal to you.</p>

      <h3>Logs</h3>
      <p>To run and debug the bot, we keep application logs. A log line can include your user ID, the ID of the server, channel and message where you used a command, which command it was, how long it took and why it failed. When the bot joins a server, the log records that server’s name and ID. Logs don’t record what you write.</p>

      <h3>Data used only temporarily</h3>
      <ul>
        <li><strong>Messages.</strong> Fluxer sends the bot the messages in every channel it can see. The bot reads them only to find its commands and mentions of itself. It doesn’t save or log message content. Text you give a command, such as a caption, is used to answer it and then forgotten; only your bio and birthday are saved.</li>
        <li><strong>Pictures.</strong> Picture commands download the picture you attach or reply to, or a user’s avatar, from Fluxer’s own servers. The picture is edited in memory, the result is posted, and nothing is saved.</li>
        <li><strong>Server member list.</strong> To post birthday wishes and answer <code>birthday upcoming</code>, the bot checks who is a member of the server. It keeps that answer in memory for 30 minutes at most and never saves it.</li>
        <li><strong>Reactions and cooldowns.</strong> Whether a GIF action can still be returned, and how long you must wait before the next command, are kept in memory only.</li>
      </ul>

      <h3>What we don’t collect</h3>
      <p>The bot only sees direct messages that you send to it. It doesn’t track your online status or activity, and has no AI features. We never receive your email address, IP address or payment details.</p>
    </section>

    <section id="use" aria-labelledby="use-title">
      <h2 id="use-title"><span class="mono">{{ number('use') }}</span> How we use it</h2>
      <ul>
        <li><strong>To run the bot’s features:</strong> GIF action counters, love scores and the <code>top ship</code> board, marriages, profiles and birthday wishes.</li>
        <li><strong>To show your public info:</strong> anyone in a server with the bot can see your profile (<code>a!profile</code>), with your bio, spouse and wedding date, birthday and favourite actions. Your birthday is shown as a day and month only; the year is never shown to anyone. Birthday wishes are posted in the server’s birthday channel, and the <code>top ship</code> board shows display names and scores.</li>
        <li><strong>To keep the bot working:</strong> fix bugs and prevent abuse.</li>
      </ul>
      <p>We don’t sell your data or use it for advertising.</p>
      <p>Ayuayu is run and hosted in the European Union, so the EU’s General Data Protection Regulation (GDPR) applies to the data it processes. Under the GDPR, we process your data because it is needed to provide the features you ask for, and logs and server boards based on our legitimate interest in running a working bot.</p>
    </section>

    <section id="share" aria-labelledby="share-title">
      <h2 id="share-title"><span class="mono">{{ number('share') }}</span> Who we share it with</h2>
      <ul>
        <li><strong>Fluxer</strong>, which carries every message the bot sends. <a href="https://fluxer.com/privacy" target="_blank" rel="noopener noreferrer">Fluxer’s own privacy policy</a> applies.</li>
        <li><strong>PulseHeberg (SERVERD SAS)</strong>, which hosts our server in the European Union.</li>
        <li><strong>nekos.best</strong>, where the GIFs come from. The bot only asks it for GIF links and sends it nothing about you.</li>
        <li><strong>Other users</strong>, who can see your public info as described above.</li>
      </ul>
      <p>We don’t share your data with anyone else.</p>
    </section>

    <section id="retention" aria-labelledby="retention-title">
      <h2 id="retention-title"><span class="mono">{{ number('retention') }}</span> How long we keep it</h2>
      <ul>
        <li><strong>Bio and birthday:</strong> until you remove them or ask us to delete them.</li>
        <li><strong>Marriage:</strong> until either spouse divorces.</li>
        <li><strong>Proposals:</strong> deleted once answered, or after they expire (24 hours).</li>
        <li><strong>Action counters, <code>ship</code> results and first and last use dates:</strong> until you ask us to delete them. They are not deleted automatically at the moment.</li>
        <li><strong>Server settings and posted birthday wishes:</strong> until the server’s admins change them or ask us to delete them.</li>
        <li><strong>Logs:</strong> kept in a fixed amount of space (200 MB): the oldest lines are deleted automatically as new ones are written, and all of them each time the bot is updated.</li>
      </ul>
    </section>

    <section id="rights" aria-labelledby="rights-title">
      <h2 id="rights-title"><span class="mono">{{ number('rights') }}</span> Your rights</h2>
      <p>You can remove some data yourself: <code>a!bio remove</code> clears your bio, <code>a!birthday remove</code> forgets your birthday, and <code>a!divorce</code> ends a marriage.</p>
      <p>Under the GDPR, you can also ask us to:</p>
      <ul>
        <li>tell you what data we hold about you, or give you a copy of it;</li>
        <li>correct it;</li>
        <li>delete it;</li>
        <li>stop or limit a use of your data.</li>
      </ul>
      <p>Send your request by email. We will check that the request comes from your Fluxer account and answer within one month.</p>
      <p>You can also complain to a data protection authority in the European Union, for example the one in the country where you live.</p>
    </section>

    <section id="security" aria-labelledby="security-title">
      <h2 id="security-title"><span class="mono">{{ number('security') }}</span> Security</h2>
      <p>Data is stored in a password-protected database on our server. Neither the database nor the logs can be reached from the internet, and only the bot’s operator has access to them.</p>
    </section>

    <section id="children" aria-labelledby="children-title">
      <h2 id="children-title"><span class="mono">{{ number('children') }}</span> Children</h2>
      <p>Ayuayu is meant for people who meet Fluxer’s minimum age in their country. If you believe a child below that age uses the bot, contact us and we will delete their data.</p>
    </section>

    <section id="changes" aria-labelledby="changes-title">
      <h2 id="changes-title"><span class="mono">{{ number('changes') }}</span> Changes to this policy</h2>
      <p>If we change this policy, we will update the date at the top.</p>
    </section>
  </LegalPage>
</template>
