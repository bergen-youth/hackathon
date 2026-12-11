<script lang="ts">
  import Shell from '#lib/components/Shell.svelte';
  import CalloutBox from '#lib/components/CalloutBox.svelte';

  const projects = [
    'A mobile app that helps the visually impaired navigate the real world',
    'An AI recipe builder to improve nutrition and variety in refugee camps',
    'A mapping system that finds safe walking routes through a neighborhood',
    "A DMV RPG that turns passing your driver's test into a game",
    'A study app that grades you on whether you can teach the material to an AI',
    'A financial budgeting app for teens, making it easy to save toward real goals',
    'A water-usage estimator for your interactions with AI chatbots',
    'An app to help you actually learn CSS, not just copy it',
    'A virtual drum kit you can play from your keyboard',
    'and much more!'
  ];
</script>

<!-- PLACEHOLDER: copied from Y26/+page.svelte. Everything below is still the 2026 content. -->
<Shell title="2027 Hackathon">
  <div class="mx-auto max-w-3xl space-y-6 px-4 py-8 text-lg leading-relaxed">
    <!-- Callout Boxes - responsive stack on mobile -->
    <div class="flex flex-col gap-4 sm:flex-row">
      <CalloutBox title="Date & Time">
        <div class="flex flex-col gap-y-2">
          <div>April 17, 2027</div>
          <div>9am - 9pm</div>
        </div>
      </CalloutBox>
      <CalloutBox title="Location">
        <div class="flex flex-col gap-y-2">
          <div>Bergen Tech High School</div>
          <div>Teterboro NJ</div>
        </div>
      </CalloutBox>
      <CalloutBox title="Theme">Build and Learn</CalloutBox>
    </div>

    <!-- Action Buttons
    <div class="flex flex-wrap items-center gap-3">
      <Button href={urls.y26EventSummary} label="Event summary" size="sm" external />
      <Button href={urls.y26Photos} label="Photos" size="sm" variant="secondary" />
      <Button href={urls.y26Prizes} label="Prizes" size="sm" variant="secondary" />
      <Button href={urls.y26Sponsors} label="Our sponsors" size="sm" variant="secondary" />
    </div>
    -->

    <p class="font-light text-gray-800">
      The 2027 Bergen Tech Hackathon is scheduled to take place on Saturday, April 17, 2027 at the Bergen County Technical High School at
      Teterboro. This is a great opportunity for students to learn and build software
    </p>
    <p class="font-light text-gray-800">
      Last year was our best year yet! We want to thank you — our sponsors, donors, speakers, judges, mentors, teachers and families — for
      making it possible. Not one piece of this event happens without you.
    </p>

    <p class="font-light text-gray-800">
      The event grew again, with 130 high school students from both the Teterboro and Paramus campuses registering to compete. Students
      formed 39 teams for a 12-hour "Build" themed sprint — going from a blank screen to a working demo in a single day. From idea
      generation, to building, to final presentations in front of industry judges, the creativity and ambition on display was genuinely
      extraordinary.
    </p>

    <p class="font-light text-gray-800">
      We awarded $4,500 in prizes across 13 categories, recognizing everything from best use of AI and most technically ambitious build to
      social impact, design, and rookie team of the year.
    </p>

    <!-- Projects Section -->
    <div>
      <h3 class="mb-4 text-xl font-semibold text-gray-800">A few example projects</h3>
      <ul class="space-y-3">
        {#each projects as project (project)}
          <li class="flex items-start gap-3 font-light text-gray-800">
            <span class="mt-1 text-yellow-500">&#9679;</span>
            {project}
          </li>
        {/each}
      </ul>
    </div>
    <div>
      <h3 class="mb-4 text-xl font-semibold text-gray-800">What to expect in 2027</h3>
      <p class="font-light text-gray-800">
        Computer Science, as a discipline, is evolving rapidly. With Generative AI, students can push the boundaries of their creativity.
        The possibilities are endless and creativity is being pushed to new frontiers. We can only imagine what some of these bright
        students will build in 2027.
      </p>
    </div>
  </div>
</Shell>
