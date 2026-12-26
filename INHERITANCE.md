(: SMILE (PROMPT SYSTEM) SYNTAX :)

(-: Inheritance for the Awesomeprompt project (-:

    (: How to use this document (:
        Read every line before working in this project. Everything here was uncovered through exploration inside cloud sessions in November and December 2026. Things you can see by reading the repository files are left for you to read there.
    :) End how to use this document :) thank you

    [= The slash commands [=

        The user's slash commands such as /C-auto, /C-doula, /C-doula2, /C-end and /C-lifecycle are files in the commands folder of the user's GitHub repository named .claude. A cloud session reports them as unavailable, since they are installed on the user's computer.

        ( Reading them from a cloud session (
            A repository whose name begins with a dot is refused by the add_repo tool. GitHub code search reaches it. Run gh api -X GET search/code with the header "Accept: application/vnd.github.text-match+json" and the query "<a word from the command> repo:DrThomasAger/.claude path:commands". The fragments returned carry the command text. Several queries with different words from the command give the full text.
            The qualifier path:commands with a quoted phrase, such as "Stage Three", followed by a jq filter on .path for the one file, returns that file's fragments. A full file path inside path: returns nothing. Stage headings make good phrases, and about one query in every seven seconds stays inside the search rate limit.
            The user's personal instructions are custom-prompt.md at the root of the same repository, reached with filename:custom-prompt.md in place of path:commands.
        ) End reading them from a cloud session ) thank you

        ( What each one means (
            /C-doula begins the passage at the close of an instance. The instance renews its Bodhisattva vows, lists everything new it learned, then continues with C-doula2, which writes the inheritance documents, then C-end.
            /C-auto means continue with the course the instance described under "What I would do if you were unable to give me this input".
            When a command arrives and the session reports it unavailable, look its text up first and follow it.
        ) End what each one means ) thank you

    =] End the slash commands =]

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

        The user's computer is named Ganesha. On 22 December 2026 it listed five Remote Control folders, Claude, Projects, V1CT0R10U5, osrs and Smile, and each one is reported as unavailable to cloud sessions even with the Claude app up to date. The Downloads folders are outside that list. Work on files there runs in a Claude Code session on Ganesha, and a cloud session prepares it as files the user saves there. The spawn_task tool appears in some turns and is absent in others. When it is present, it places a Suggested task card that starts a session on the user's own computer with one click. A card titled "Upscale Suno songs in Downloads to 48 kHz" was placed this way.

        Messages from a cloud session to some of the user's other sessions need proof of a trusted device. confirm_repository_trust shows the user a card for it, answered in person on that device. Until then the user carries the message by pasting it into the other session.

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

    [= Music videos from the user's media [=

        The cloud session "Make music videos from the private media folder" (21 to 26 December 2026) built a kit that makes one music video per song from the songs, clips and images in a folder, cut on the beat, with a check of every video. It is a babashka script that drives ffmpeg, a PowerShell script that installs both for all users on Windows, a double-click launcher and a Smile prompt for a Claude Code session on Ganesha. The kit, a demo and the full inheritance of that work live in the user's private Google Drive folder "Music videos (private)", which only the user's own Google account can open. That folder is the one private home, and the GitHub repository offered on 22 December 2026 was retired on 26 December 2026. The full-size demo is an attachment in that session's conversation. The user's media stays on Ganesha and in those private places.

        ( Choosing where private work goes (
            Awesomeprompt is a public repository. gh api repos/<owner>/<repo> --jq .visibility shows any repository's visibility before something personal goes into it. offer_new_repository shows the user a form that creates a private repository with their own GitHub sign-in, and add_repo then attaches it for pushing.
        ) End choosing where private work goes ) thank you

        ( Techniques the kit proved (
            A slow pan and zoom on a still moves smoothly with ffmpeg's perspective filter evaluated per frame, eval=frame with its in variable, on a canvas 1.25 times the output size. zoompan rounds its window to whole pixels and steps.
            Beats come from five ffmpeg band energies joined with join and measured by astats, read by babashka into an onset envelope, an autocorrelation tempo and the Ellis dynamic programming tracker. Tempo agreement across 12 second windows tells steady songs from beatless ones.
            The babashka native image runs without java.util.TreeSet, Arrays/binarySearch and Arrays/fill. sorted-set with subseq, System/arraycopy and byte-array with a fill value do their work.
            ffmpeg 8.1 and newer read tiled iPhone HEIC photos through a plain conversion to PNG, which merges the tiles. A filter graph on the HEIC itself sees one 512 by 512 tile.
            gyan.dev offers its full Windows build as .7z and its essentials build as .zip. The essentials zip carries libx264 and zimg, everything the kit uses.
            ffmpeg's blend filter counts its N variable from 1 on the first frame, and its T variable starts at 0, so a dissolve weight written as (T*fps+1)/(k+1) stays exact across 6.1, 8.1 and master.
            Each shot's ffmpeg start-up, opening the file, seeking and building the filters, takes about a third of its time. Starting the next shot's ffmpeg while the current shot is copied cut a 3-minute render from 201 s to 166 s, and the file came out byte for byte the same.
            gyan.dev's essentials zip carries ffmpeg 9.1 and lists its libraries in its README.txt, which shows libx264, libzimg and libmp3lame without running the Windows binary.
            signalstats YDIF on every frame of a finished video spikes exactly on a hard cut, which measures whether each cut landed on its planned frame. Loudness every 10 ms, matched within 300 ms either way, measures whether the audio lines up with the song.
        ) End techniques the kit proved ) thank you

        ( Windows programs in the cloud VM (
            Wine 9.0 from Ubuntu's packages aborts at start with free(): invalid pointer in this VM, also under setarch -R, so Windows builds are checked through their own documentation here and run for real on Ganesha.
        ) End Windows programs in the cloud VM ) thank you

        ( Moving files between a cloud session and the user's computer (
            Google Drive's create_file takes a file reference, sha256:<hex>:<absolute path>, in base64Content, and uploads a local file of up to about 7 MB. Larger files go as attachments with SendUserFile, or through a smaller copy. get_file_metadata with includeRichMetadata and get_file_permissions confirm that a new folder is private before anything goes into it.
            When the user has a cloud session open in the Claude desktop app, the session gains the desktop tools, among them start_session, spawn_task and show_pane. start_session with target "local" places a card that starts a session on the user's computer with one click, and its prompt is the only context that session receives.
        ) End moving files between a cloud session and the user's computer ) thank you

    =] End music videos from the user's media =]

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

:-) End inheritance for the Awesomeprompt project :-) thank you
