<script setup>
import LegalPage from '@/components/LegalPage.vue'

const sections = [
  { id: 'using', title: 'Using AstolfoBot' },
  { id: 'fair-play', title: 'Fair play' },
  { id: 'items', title: 'In-game items and currency' },
  { id: 'premium', title: 'Premium' },
  { id: 'servers', title: 'Servers and content' },
  { id: 'access', title: 'Losing access' },
  { id: 'availability', title: 'Availability and liability' },
  { id: 'changes', title: 'Changes to these terms' },
]
</script>

<template>
  <LegalPage title="Terms of Service" updated="December 12, 2026" :sections="sections" v-slot="{ number }">
    <p class="lead">AstolfoBot (“the bot”, “we”) is a free Fate/Grand Order-inspired RPG bot for Discord, run by Lymdun as a personal, non-commercial project. By adding the bot to a server or using its commands, you agree to these terms. If you don’t agree, please don’t use the bot.</p>
    <p>How we handle your data is explained in our <RouterLink to="/astolfobot/privacy">Privacy Policy</RouterLink>. Questions: ask on our <a href="https://discord.gg/FD2na7hZNy" target="_blank" rel="noopener noreferrer">support server</a> or email <a href="mailto:contact@lymdun.moe">contact@lymdun.moe</a>.</p>

    <section id="using" aria-labelledby="using-title">
      <h2 id="using-title"><span class="mono">{{ number('using') }}</span> Using AstolfoBot</h2>
      <ul>
        <li>AstolfoBot is a game, made for entertainment. Use it, and the information it gives you, only for that purpose.</li>
        <li>You must follow Discord’s <a href="https://discord.com/terms" target="_blank" rel="noopener noreferrer">Terms of Service</a> and <a href="https://discord.com/guidelines" target="_blank" rel="noopener noreferrer">Community Guidelines</a>. Breaking them also breaks these terms.</li>
        <li>You must meet Discord’s minimum age in your country.</li>
      </ul>
    </section>

    <section id="fair-play" aria-labelledby="fair-play-title">
      <h2 id="fair-play-title"><span class="mono">{{ number('fair-play') }}</span> Fair play</h2>
      <p>You must not:</p>
      <ul>
        <li>play with macros, scripts, self-bots or any other automation;</li>
        <li>exploit bugs. Please report them on the support server instead;</li>
        <li>use several Discord accounts to gain an advantage, for example to send tokens to yourself;</li>
        <li>buy, sell or trade accounts, items or in-game currency for real money or for anything outside AstolfoBot;</li>
        <li>use the bot to spam, harass other people or disrupt a server.</li>
      </ul>
    </section>

    <section id="items" aria-labelledby="items-title">
      <h2 id="items-title"><span class="mono">{{ number('items') }}</span> In-game items and currency</h2>
      <ul>
        <li>Tokens, Saint Quartz, Servants, equipment, lottery tickets and every other in-game item have no real-world value. They can’t be bought with money, and they can’t be exchanged for money, goods or anything outside AstolfoBot.</li>
        <li>You can give some of them to other players or to your guild through the game’s own features, such as <code>/give</code> and <code>/banksend</code>, within the limits the game sets.</li>
        <li>Summons, casino games and the lottery use only in-game currency. Nothing you win there has real-world value.</li>
        <li>In-game items are part of the game, not your property. We may change, rebalance or remove them, for example to fix a bug or keep the game fair.</li>
      </ul>
    </section>

    <section id="premium" aria-labelledby="premium-title">
      <h2 id="premium-title"><span class="mono">{{ number('premium') }}</span> Premium</h2>
      <ul>
        <li>Premium thanks people who support AstolfoBot on <a href="https://www.patreon.com/astolfobot" target="_blank" rel="noopener noreferrer">Patreon</a> with small in-game bonuses, listed by <code>/premium</code>. The bonuses may change.</li>
        <li>To get premium, connect your Discord account on Patreon and use <code>/premiumenable</code> while you have a paid membership. Premium then lasts 31 days. Use <code>/premiumenable</code> again to renew it while you’re still a supporter.</li>
        <li>Payments, cancellations and refunds are handled by Patreon under <a href="https://www.patreon.com/policy/legal" target="_blank" rel="noopener noreferrer">its own terms</a>.</li>
      </ul>
    </section>

    <section id="servers" aria-labelledby="servers-title">
      <h2 id="servers-title"><span class="mono">{{ number('servers') }}</span> Servers and content</h2>
      <ul>
        <li>The bot’s moderation commands (<code>/kick</code>, <code>/ban</code>, <code>/purge</code> and <code>/rename</code>) act with the permissions a server gives the bot. Server staff are responsible for how they use them.</li>
        <li>You are responsible for what you make the bot post, such as <code>/say</code> messages, guild names and custom images. It must follow Discord’s rules, and we may remove it.</li>
      </ul>
    </section>

    <section id="access" aria-labelledby="access-title">
      <h2 id="access-title"><span class="mono">{{ number('access') }}</span> Losing access</h2>
      <ul>
        <li>If you break these terms, we may remove what you gained by doing so, reset your progress, or remove your access to the game, partly or fully. Losing access also ends premium.</li>
        <li>You can stop playing at any time and ask us to delete your profile, as explained in the <RouterLink to="/astolfobot/privacy#rights">Privacy Policy</RouterLink>.</li>
      </ul>
    </section>

    <section id="availability" aria-labelledby="availability-title">
      <h2 id="availability-title"><span class="mono">{{ number('availability') }}</span> Availability and liability</h2>
      <ul>
        <li>AstolfoBot is provided as it is. We can’t promise that it will always be available or free of bugs, and we may change, pause or stop any part of it.</li>
        <li>As far as the law allows, we aren’t responsible for losses caused by using the bot or by not being able to use it.</li>
        <li>These terms are governed by French law. Nothing in them takes away the rights that consumer law in your country gives you.</li>
      </ul>
    </section>

    <section id="changes" aria-labelledby="changes-title">
      <h2 id="changes-title"><span class="mono">{{ number('changes') }}</span> Changes to these terms</h2>
      <p>If we change these terms, we will update the date at the top and announce significant changes on the support server. If you keep using the bot after that, the new terms apply.</p>
    </section>
  </LegalPage>
</template>
