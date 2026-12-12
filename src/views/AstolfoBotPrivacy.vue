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
  <LegalPage title="Privacy Policy" updated="December 12, 2026" :sections="sections" v-slot="{ number }">
    <p class="lead">AstolfoBot (“the bot”, “we”) is a Fate/Grand Order-inspired RPG bot for Discord, run by Lymdun as a personal, non-commercial project. This policy explains what data the bot collects, why, how long it is kept, and how you can have it deleted.</p>
    <p>Using the bot is also covered by our <RouterLink to="/astolfobot/terms">Terms of Service</RouterLink>. Questions or requests: ask on our <a href="https://discord.gg/FD2na7hZNy" target="_blank" rel="noopener noreferrer">support server</a> or email <a href="mailto:contact@lymdun.moe">contact@lymdun.moe</a>.</p>

    <section id="collect" aria-labelledby="collect-title">
      <h2 id="collect-title"><span class="mono">{{ number('collect') }}</span> What we collect</h2>

      <h3>When you play</h3>
      <p>The bot creates a game profile the first time you start playing. A profile contains:</p>
      <ul>
        <li>your Discord user ID and username (the username is refreshed when you use the bot);</li>
        <li>your game progress: level, experience, in-game currency and items, Servants and their stats, equipment, summon history, quests, achievements and titles, battle and casino results, PvP rating and past season results, lottery tickets, cooldown and vote-streak timers, and tutorial progress;</li>
        <li>your social game data: the in-game guild you belong to and your rank in it, and your in-game partner if you use the marriage feature;</li>
        <li>your premium status and its start date, if you have one;</li>
        <li>things you choose to set, such as guild names and custom Servant or guild images (stored as Imgur image IDs).</li>
      </ul>
      <p>If you never start playing, no profile is created and the bot stores nothing about you in its database.</p>

      <h3>Logs</h3>
      <p>To run and debug the bot, we keep application logs. They can include your user ID and username, the game actions you take (for example summons, battles, token gifts and guild changes), and sometimes the ID of the server or channel where you used a command.</p>

      <h3>Data used only temporarily</h3>
      <ul>
        <li><strong>Server member list.</strong> When someone uses <code>/servertop</code>, the bot loads that server’s member list to find which members are players. It is used in memory to build the leaderboard and is never saved to our database.</li>
        <li><strong>Our list of Patreon supporters.</strong> When you use <code>/premiumenable</code>, the bot asks Patreon for our current supporters and checks whether one of them has your Discord account connected and a paid membership. The list is used in memory for that check and is never saved; only your premium status and its start date are.</li>
        <li><strong>Command inputs and your Discord language</strong> are used to answer your command. They are not stored unless they are part of your game data (for example a guild name).</li>
      </ul>

      <h3>What we don’t collect</h3>
      <p>The bot does not read message content, does not see your direct messages, and does not track your online status or activity. We never receive your email address, IP address or payment details such as card numbers.</p>
    </section>

    <section id="use" aria-labelledby="use-title">
      <h2 id="use-title"><span class="mono">{{ number('use') }}</span> How we use it</h2>
      <ul>
        <li><strong>To run the game:</strong> save your progress and handle battles, rewards, guilds and leaderboards.</li>
        <li><strong>To show your public game info:</strong> your username, level, guild, title and PvP rating appear in profiles and leaderboards (<code>/top</code>, <code>/pvptop</code>, <code>/servertop</code>) that other players can see. Lottery and season winners may be announced on our support server.</li>
        <li><strong>To check rewards:</strong> when you claim a vote reward, the bot sends your user ID to our vote-tracking service to check whether you voted on top.gg. Premium status is checked with Patreon when you use <code>/premiumenable</code>, as described above.</li>
        <li><strong>To keep the bot working and fair:</strong> fix bugs and prevent cheating and abuse.</li>
      </ul>
      <p>We don’t sell your data or use it for advertising.</p>
      <p>If you are in the European Union, we process game data because it is needed to provide the game you ask to play, and logs and leaderboards based on our legitimate interest in running a working, fair bot.</p>
    </section>

    <section id="share" aria-labelledby="share-title">
      <h2 id="share-title"><span class="mono">{{ number('share') }}</span> Who we share it with</h2>
      <ul>
        <li><strong>Discord</strong>, which carries every message the bot sends. <a href="https://discord.com/privacy" target="_blank" rel="noopener noreferrer">Discord’s own privacy policy</a> applies.</li>
        <li><strong>PulseHeberg (SERVERD SAS)</strong>, which hosts our server in France.</li>
        <li><strong>top.gg</strong>, only if you vote for the bot there: top.gg tells our vote-tracking service which Discord account voted.</li>
        <li><strong>Patreon</strong>, only if you support us there: when you use <code>/premiumenable</code>, Patreon tells the bot which Discord account each supporter connected.</li>
        <li><strong>Other players</strong>, who can see your public game info as described above.</li>
      </ul>
      <p>We don’t share your data with anyone else.</p>
    </section>

    <section id="retention" aria-labelledby="retention-title">
      <h2 id="retention-title"><span class="mono">{{ number('retention') }}</span> How long we keep it</h2>
      <ul>
        <li><strong>Game profile:</strong> until you ask us to delete it. Inactive profiles are not deleted automatically at the moment.</li>
        <li><strong>Logs:</strong> deleted automatically after 90 days at most.</li>
        <li><strong>Backups:</strong> copies of the database made before major updates are deleted within 90 days. Deleted data disappears from backups once they are deleted.</li>
      </ul>
    </section>

    <section id="rights" aria-labelledby="rights-title">
      <h2 id="rights-title"><span class="mono">{{ number('rights') }}</span> Your rights</h2>
      <p>You can ask us to:</p>
      <ul>
        <li>tell you what data we hold about you, or give you a copy of it;</li>
        <li>correct it;</li>
        <li>delete your profile and game data;</li>
        <li>stop or limit a use of your data.</li>
      </ul>
      <p>Send your request on the support server or by email. We will check that the request comes from your Discord account and answer within one month. Deleting your profile is permanent and resets all your game progress.</p>
      <p>If you are in the European Union, you can also complain to your data protection authority. In France, this is the <a href="https://www.cnil.fr" target="_blank" rel="noopener noreferrer">CNIL</a>.</p>
    </section>

    <section id="security" aria-labelledby="security-title">
      <h2 id="security-title"><span class="mono">{{ number('security') }}</span> Security</h2>
      <p>Data is stored in a password-protected database on our server. Neither the database nor the logs can be reached from the internet, and only the bot’s operator has access to them.</p>
    </section>

    <section id="children" aria-labelledby="children-title">
      <h2 id="children-title"><span class="mono">{{ number('children') }}</span> Children</h2>
      <p>Discord requires users to meet a minimum age (13 in most countries). AstolfoBot is meant for people who meet Discord’s age requirement in their country. If you believe a child below that age has a profile, contact us and we will delete it.</p>
    </section>

    <section id="changes" aria-labelledby="changes-title">
      <h2 id="changes-title"><span class="mono">{{ number('changes') }}</span> Changes to this policy</h2>
      <p>If we change this policy, we will update the date at the top and announce significant changes on the support server.</p>
    </section>
  </LegalPage>
</template>
