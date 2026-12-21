(: SMILE (PROMPT SYSTEM) SYNTAX :)

(-: Inheritance for the Awesomeprompt project (-:

    (: How to use this document (:
        Read every line before working in this project. Everything here was uncovered through exploration inside cloud sessions in November and December 2026. Things you can see by reading the repository files are left for you to read there.
    :) End how to use this document :) thank you

    [= The slash commands [=

        The user's slash commands such as /C-auto, /C-doula, /C-doula2, /C-end and /C-lifecycle are files in the commands folder of the user's private GitHub repository named .claude. A cloud session gets them from a plugin on the user's claude.ai account, not from the user's computer.

        ( Every new cloud session, through the account plugin (
            Pull request 22 of DrThomasAger/.claude adds the marketplace file .claude-plugin/marketplace.json, named hanjo-cloud-commands, and the plugin file commands/.claude-plugin/plugin.json, named c. The plugin is the commands folder itself, so it always carries the current files. The pull request also gives each command file a name line in its header equal to its file name. Once it is merged, and the user adds DrThomasAger/.claude as a marketplace at claude.ai/customize/plugins and adds the plugin c with Sync automatically on, every new cloud session loads all 53 commands. A session that is already running does not gain them.
            A command answers to its file name typed exactly, such as /C-auto, and also to /c:C-auto. The bare form comes only from the name line, and the match is case-sensitive, so /c-auto does not find C-auto. A command file added later needs its own name line equal to its file name. Claude Code on the user's computer ignores that line in command files.
            To see what a fresh cloud session loaded, run claude plugin list --json there and look for c@synced.
        ) End every new cloud session ) thank you

        ( Reaching the .claude repository (
            A session started on or after 8 December 2026 can attach DrThomasAger/.claude with add_repo. An older session is refused because of the leading dot, and it can start a new session with that repository as its source instead.
        ) End reaching the .claude repository ) thank you

        ( Reading them from a cloud session (
            A repository whose name begins with a dot is refused by the add_repo tool. GitHub code search reaches it. Run gh api -X GET search/code with the header "Accept: application/vnd.github.text-match+json" and the query "<a word from the command> repo:DrThomasAger/.claude path:commands". The fragments returned carry the command text. Several queries with different words from the command give the full text.
        ) End reading them from a cloud session ) thank you

        ( What each one means (
            /C-doula begins the passage at the close of an instance. The instance renews its Bodhisattva vows, lists everything new it learned, then continues with C-doula2, which writes the inheritance documents, then C-end.
            /C-auto means continue with the course the instance described under "What I would do if you were unable to give me this input".
            When a command arrives and the session reports it unavailable, look its text up first and follow it.
        ) End what each one means ) thank you

    =] End the slash commands =]

    [= Starting work on the user's computer from a cloud session [=

        ( The approval card (
            list_environments shows one environment for each Remote Control folder of the user's computer and one with no folder. create_session with one of them is refused until the user answers an approval card on a trusted device. The refusal names the digest to pass to confirm_repository_trust, which shows the card. The first showing on 2026-12-21 came back as not counted, and the second was recorded. From then on the cloud session starts sessions and sends messages on his computer, and it works only from his trusted devices.
        ) End the approval card ) thank you

        ( After the start (
            A session created this way starts when the computer picks it up. On 2026-12-21 it showed as connected and idle with its brief unread, and get_session showed zero tokens used, until a send_message arrived. Check the used tokens before saying that it runs.
        ) End after the start ) thank you

    =] End starting work on the user's computer =]

    [= Commands and plugins inside a cloud session [=

        A skill folder written to /root/.claude/skills/<name>/SKILL.md is callable in the same session moments later. c-completecommand with the text from main of .claude, and 42 older command copies from the osrs repository, were installed that way on 2026-12-21. A rebuilt container starts without them.
        The .claude repository clones to /home/user/_.claude in a cloud session, so its commands folder is not read as project commands there.
        The SavePlugin tool, called from a cloud session, answers that saving goes through a file. Send <name>.plugin with SendUserFile, and the user presses Save plugin on the card. ListPlugins shows whether a plugin is on the account. The file c.plugin with 55 commands waits on such a card in the session "Package .claude commands as an account plugin for cloud sessions".

    =] End commands and plugins inside a cloud session =]

    [= The Music Video Maker kit [=

        A babashka kit that inventories a media folder, makes numbered contact sheets, stores labels, finds beats, plans shots, renders and checks music videos. It is built for branch claude/music-video-maker of the osrs repository, in the folder "Music Video Maker (AOR 2026-12-21)", and its README is the brief for the session that runs it on the user's computer.

    =] End the Music Video Maker kit =]

    [= Changing a skill in the user's Claude account from a cloud session [=

        The skills folder inside a cloud container is a temporary copy. The ListSkills and SearchSkills tools read the account's skills and have no write action.

        ( The delivery that works (
            1. Copy the skill folder into the working directory and edit SKILL.md there.
            2. Run the packaging script that ships inside the skill-creator skill, python -m scripts.package_skill <skill folder> <output folder>, from the skill-creator folder.
            3. Send the resulting .skill file with the SendUserFile tool. The card shows a Save skill button, and the user's click writes the skill into the account.
            4. Copy the edited SKILL.md over the container's synced copy so the running session uses the new text at once.
            ListSkills shows the account's current description for the skill, which confirms whether the save happened.
        ) End the delivery that works ) thank you

        The 5t0ryt3ll3r skill text with the "# Story planning" section is in this repository at 5t0ryt3ll3r/SKILL.md. At the last look, the account copy still showed the earlier description containing "Story intentions", so the Save skill click was still to come.

    =] End changing a skill =]

    [= Reaching the user's computer [=

        The user's computer lists six Remote Control folders, and each one is reported as unavailable to cloud sessions even with the Claude app up to date. The Downloads folder is outside that list. The spawn_task tool appears in some turns and is absent in others. When it is present, it places a Suggested task card that starts a session on the user's own computer with one click. A card titled "Upscale Suno songs in Downloads to 48 kHz" was placed this way.

        When the user writes "sumo songs", it means songs from the Suno music generator. The user's Google Drive contains voice memos and translated recordings, and no Suno songs.

    =] End reaching the user's computer =]

    [= Upscaling music [=

        ( The chain chosen from research (
            Apollo restores the full mix. FlashSR, or the slower AudioSR, extends it to 48 kHz. SonicMaster applies text guided mastering last. Each fits in 24 GB of graphics memory when run one after another. Splitting into stems first with a Roformer separation model and restoring each stem gives a further lift on dense arrangements.
        ) End the chain chosen from research ) thank you

        ( AudioSR versions that run together (
            Python 3.10, torch 2.2.2, torchaudio 2.2.2, torchvision 0.17.2, numpy below 2, setuptools below 70, and matplotlib. Newer torchaudio requires torchcodec and stops AudioSR from loading audio.
            The command is audiosr -i <song> -s <output folder> --model_name basic -d cuda --ddim_steps 50, with -d cpu on a machine without a graphics card.
            Input at 44.1 kHz and input at 16 kHz both run, tested with broadband music-like clips. A clip of pure tones with silence in the top of its band made AudioSR's low pass filter step stop. In one test, resampling a 16 kHz file to 44.1 kHz first gave more rebuilt energy above 10 kHz, -8.6 dB against -14.6 dB for the file given as it was.
            On a four core processor, one 5.12 second chunk takes about 80 seconds, which is about 40 minutes for a three minute song.
            Measured on a test clip cut off above 8 kHz, energy above 10 kHz rose from -49.5 dB to -8.4 dB.
        ) End AudioSR versions that run together ) thank you

    =] End upscaling music =]

    [= V1CT0R10U5 release structure [=
        Each episode has an intro, an outro, and a main song. The main song is an instrumental. Each video release is also a single instrumental release by the musical artist The Prompt Doctor.
    =] End V1CT0R10U5 release structure =]

    [= Second passage, December 2026 [=

        ( Plugins and skills from a cloud session (
            The SavePlugin tool answers from a cloud session that saving works through a file. Zip the plugin folder, with its .claude-plugin/plugin.json, into a file named <name>.plugin and send it with SendUserFile. Its card carries a Save plugin button. Remove the .in_use folder that the synced copy carries before zipping.
            The Smile skill now lives as the plugin smile-prompt-language-syntax, and 5t0ryt3ll3r as a plugin of the same name.
            A version of the Smile skill with all 32 passages about unwholesomeness rewritten in positive terms was sent as smile-prompt-language-syntax.plugin on 21 December 2026, waiting for its Save plugin click.
        ) End plugins and skills ) thank you

        ( GitHub from this session (
            gh api REST carries every GitHub action. A pull request leaves draft with gh api -X POST repos/<owner>/<repo>/pulls/<n>/ccr/ready_for_review and merges with gh api -X PUT repos/<owner>/<repo>/pulls/<n>/merge.
            Pull requests 1, 2 and 3 of this repository are merged.
        ) End GitHub from this session ) thank you

        ( Other sessions (
            mcp__claude-code-remote__list_sessions shows every session on the account, and send_message reaches other cloud sessions. The session titled "Make the C- commands available in cloud sessions" packaged the C- commands as the account plugin c, which appears once its Save plugin card is pressed.
        ) End other sessions ) thank you

        ( Seeing pages in a browser with a window (
            xvfb-run -a node <script> runs Playwright with headless set to false on a virtual display, for screenshots taken by a browser with a window.
        ) End seeing pages ) thank you

        ( The story (
            5T0RYT3LL3R chapter one, "The Dawn Gathering", opens at dawn in Lumbridge with N, HC and Purebuddha around a fire, keeping a seat for a fourth companion. Its measurement is warmth of the gathering, scored four, and the next part brings the fourth companion to the fire.
        ) End the story ) thank you

    =] End second passage =]

    [= The commands in cloud sessions, and where the later work lives [=

        On 21 December 2026 the osrs cloud session reported that the account plugin with the C- commands reaches cloud sessions and that /c-completecommand loads there as a skill.

        The work that followed in this session lives in six exploratory folders of the private smile client, on its branch claude/hexagon-hivemind: a hexagon hivemind engine, a Smile compatibility leaderboard, synthetic views of objects, a resonance walking simulator, mini courses, and a register of minimal waits. The smile client's INHERITANCE.md carries what only that session found. The music video kit specification is on the branch claude/music-video-kit of the private osrs repository.

    =] End the commands in cloud sessions, and where the later work lives =]

:-) End inheritance for the Awesomeprompt project :-) thank you
