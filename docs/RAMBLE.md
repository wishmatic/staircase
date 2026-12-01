# Rambling

- The conversational threading.

The very format of responding and performing roleplay require a tool call that can interrupt the user and show UI to
do so. Most of what we need to do are controlled by the harness, like rolling die, a system that must also be
integrated into the interface.

What the interface needs to do is to render something depending on the output: this is our tool call and the response.
So far, nothing that particularly needs anything groundbreaking.

- System querying/game system.

This is definitionally based on tool calls. That can be implemented separately.

However, some information from the system should be in the system prompt or first part of the user prompt. We will need
to implement some kind of templating system.

- Full control of rules of operation.

SillyTavern-esque presets and rules we can set and unset. I think these should be tied to the agent personalities that
can be swapped in and out.

- Multiple agents, not just subagents.

Each input might go through an agent to determine die rolls before going through to the main storyteller. Hypebot is
a trivial example but happens in parallel to the main storyteller without any need for waiting. Image generating agents
also need to run in parallel, and based on the web event-based architecture. Grading agents work the same way.

Actually, subagents are not even used in roleplaying mode. Maybe the image generation bot.

Let's put this into perspective. Input goes through an agent before it goes through to the main agent. That defines
a single main agent, and a single input parsing agent. To get an image, the agent that generates the image simply
returns one (probably saved locally and served from the web server) based on whatever input, which also is determined
by the harness. The hypebot is a different plugin that uses the event published by the main agent (observer?) to update
itself without caring about the rest of the systems.

Sounds to me as though we do need a custom harness.

Agents also need to be swappable. A roleplaying session needs a world, and the world should define these agents, which
can change over time. Creating a new world can re-use old settings, but they still need to be provided.

- What else is in the world?

Lorebooks, character sheets, whatever we used to have in old Staircase versions.

- Is there a way to make this a general-purpose harness?

What would we want to turn off in non-roleplay mode? Input parsing would not be needed. The main storyteller would be
selectable and the available agent personas would be more limited than in roleplay mode (so the selection interface
for agents would need a way to not have them appear in that list). We would need the ability to define any MCPs; I'm
personally more fond of CLI tooling but this is not possible without a sandbox.

Even if we didn't allow for MCPs, I'd personally want memory, possibly RAG, web search, and image/video generation to
be available. It seems inflexible without MCPs, and I'd want CLI tools.

All this can be avoided without making this general purpose. A bespoke tool doesn't need an excuse to create MCP tools
or creating a sandbox; I can simply reuse old code from my CLI tools within the application as built-in.

That said... we'll have memory and RAG available anyway. Web search is probably worthwhile, and image generation is
going to be shipped too. So we could make a small feature for querying aside from the main application: "quick query
mode" that turns off all game tools, game state, and reads the agent's persona. Whatever the agent system prompt is, it
should not be "one agent per persona"; multiple personas can be represented by a single agent.

Could even be "conversational mode." Less like GM personas and more like individual personas, no need for game state
outside of the LLM's context. That's more like a "simple mode." Instead, more powerful could be user-defined modes that
turn on and off features, with sane defaults already.

- Modes, personas, agents, presets, world, session... there's a lot of moving parts.

We want to limit this as much as we can so we don't overwhelm the user. A mode makes sense. Game mode, RPG mode,
conversational mode, simple mode make sense as defaults here, and each one of them could have a different set of
options and features, and probably agents too.

Presets for rules can be tied to the mode. The agent can be tied to the mode. These are not expected to change. The
feature set can then modify them.

However, personas and world books are necessarily different. They need to be swappable. They are tied to the session.
Creating a new session should reuse the old settings, with easy buttons in the blank space to change them, or set a
default (which can be random). Personas and world books: personas can belong to worlds so they appear by default when
the persona is chosen. Personas can belong to multiple worlds.

- I feel like I should allow MCPs anyway.

Only streamable HTTP though, with a host of caveats. CLI won't work because many users may be on Windows machines only
and especially aren't technical, so the instructions to follow should be straightforward. Advanced users may add MCPs
if they really want to that are available to a special kind of agent that the main agent can subagent, or, at their own
risk, the main agent can access the MCP tools directly.

MCP results are discarded on the end of a turn and are not re-included in the context after being sent.

MCP tools should be able to be modified: individual tools turned on and off.

Possibly also consider "API shaper" - provide an API through a REST interface or an MCP and define what the agent
actually sees. More flexible, more complicated. MCPs are definitely a later feature if I ever decide to add them.

- How about context window management?

Oh yeah, that needs to be part of the harness by default.

- Hmm. MCPs sound like they'll mess with roleplaying.

If I'm as active of a dev as I'll want to be, I'll be able to add features instead of allowing users to provide their
own tools. Perhaps I should allow plugins rather than MCPs? I'd need some kind of API for Staircase to allow for this,
perhaps taking a page from SillyTavern there too.

Default list is either a direct raw link to a text file, or a GitHub repo where the script will look in some default
places (in priority precedence) to get a list of supported plugins. Plugins to be powerful should accept running their
own code and storing their own configuration, but they shouldn't be able to read the main process' secrets.

I should look at SillyTavern's popular plugins to see what is possible and the shape of my tooling for extensions.

- What should I build first?

I'd like something for me that replaces a chat agent web harness. So something that for now serves as a simple "define
your own agent and talk to it" without the rest of the tooling, and build up other tools as I get to use it. Probably
memory, image/video generation, web searching tooling, persistence of sessions, on-disk encryption (including of images
and other files), agent system prompt and tuning changes, possibly reading models lists from different providers,
providers configs, and subagents. I should also make sure agent queries can run outside of the window, so the app
can be backgrounded. Websockets?

Next after that, persona management/attachment into the system prompt. Allow system prompt builders to exclude the
persona template when personas should not be used. The builders should also be nice and user friendly to use, maybe
with blocks.

Next, maybe user profiles? Authentication as a mandatory feature, on-device encryption (kind of E2EE but not really).

- Local version versus server version.

This should be deployable as an image as well as as a client. As a server, it exposes a web page and doesn't need to be
as user-friendly (needless effort) but as a client, it should be a simple .exe or .dmg file, effectively a packaged
web app. I should look to see if something has surpassed Electron for that, but I must note that it needs to be able
to run a web service on any platform with or without NodeJS.

This probably means the server needs to be written on NodeJS and I need to start development not from a simple React
application but from the ground up, lest I need a massive refactor.

- Putting it in OpenCode is too much work.

I've tried. A lot of it can be done with plugins, but the challenge is isolation of sessions, which
cannot easily be solved. Plus the UI won't be as good. Bespoke is the way to go still, and this
is yet another piece of evidence supporting that.

A general assistant needs things like memory. That means separate memory to worlds, and indeed
separating databases, right? All things to consider.
