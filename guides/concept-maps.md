# 🕸️ Concept Maps

Every cheat sheet on CheatGrid is one of two kinds:

- **💡 Concepts** explain how something works, whatever you build it with: RAG, OAuth, Scrum, observability.
- **🛠️ Tools** cover one language, library or product: Python, Docker, LangChain, Jira.

The **Concept Maps** join the two. Each concept is linked to the tools that put it to work, and each tool to the ideas underneath it. Learned RAG? The tools that do it are one click away. Picking up Kubernetes? So are the ideas it's built on. Checklists are connected too: the [Checklists tab](#the-checklists-tab) links related work across roles. The maps grow on their own: when a new cheat sheet arrives, it shows up on the maps with its links.

Open **Concept Maps** from the top menu, right after Cheat Sheets.

## The pages

Every map clicks the same way: **one click** on a node shows its details in a card beside the network, and a **double click** goes in: a category or a roadmap opens its map, a sheet its cheat sheet, a checklist the checklist. Ctrl + click (⌘ on a Mac) does the same, except on a sheet, where it shows that sheet on its own map. The line under each network says it in words. On a phone, tap a node and use the button in its card.

- **The main Concept Maps page** shows how whole categories connect, as one network with a node for each category. A line means the two categories' sheets pair up, their tools are used together (Pandas and NumPy with Python), or they simply cover much the same ground. **Hover a line** to see what's behind it, or click a category to see all its links with their reasons. Double click a category to open its map. Below the network you can explore one sheet at a time, see the most connected concepts and tools, and pick any category's map.
- **Categories or Roadmaps.** The switch in the network's head changes what each node is. With **Roadmaps**, each node is a roadmap, and two roadmaps are linked when they share cheat sheets as steps, or when a concept sheet on one pairs with a tool sheet on the other. Double click a roadmap to go inside, to **that roadmap's own map**.
- **A category map** (DevOps, Generative AI, Data Engineering and the rest) opens with a big network of the whole category, then lists every concept with its tools and every tool with its concepts, each as a card.
- **A roadmap's map** works just like a category map, for every cheat sheet of one roadmap. Each colour is a section of the roadmap, the big nodes are its steps, numbered as on the roadmap, and the small grey ones are outside sheets that tie several steps together. Ctrl + click a sheet there to see it on its own category map.

## Find any sheet, from any map

The search box finds sheets **by name**, on any map. It sits in two places on every map page, in the head of the big network and again as a row under the switches, above the cards (on the main page, above the explorer), and typing in one fills the other. Start typing and suggestions drop down, each saying which map it lives on: type "redis" and you get **Redis · Tool · Databases map**. Pick one (click it, or use the arrow keys and **Enter**) and you land on that map with the sheet selected in the network, its links around it and its details open.

- **On a category map**, its own sheets come first (**On this map**), then matches from everywhere else (**Other maps**).
- **Whole maps** are suggested too: type "devops" to jump to the DevOps map.
- **Ctrl + click** (or **⌘ + click**) a suggestion opens it in a new tab.

While you type, the page underneath narrows to sheets whose **names** match, and the network lights them up. On the main page, only the categories that actually hold a match light up. Press **Esc** to close the suggestions and keep that view; **Clear** brings everything back.

## Text or Graph

The **Text / Graph** switch sits right under the big network, next to **All / Concepts / Tools** (which picks the sheets the cards, the explorer and the lists show). It decides how the cards (on the main page, the explorer) show their links:

- **Graph** (the default) draws each card as a small network, with the sheet in the middle and its partners around it. Every node is a link: click one, the middle one too, to open that cheat sheet, and hover it for a quick summary.
- **Text** lists them as chips you can click.

Each card also has its own 🕸️ / ☰ button, so you can switch just one card. The site remembers your page-wide choice for next time.

**Ctrl + click** (or **⌘ + click** on a Mac) on any node, in a small graph or a big network, takes you to that sheet's own Concept Map instead: its category map showing **only that sheet**, in the middle of its own graph, and selected in the big network. The search box above the cards then says **Only** and the sheet's name; click its **×** (or start typing in the search box) to see everything again. Your Concepts / Tools choice stays as it was.

## The big network

Each category map opens with a network of all its sheets. The tools and ideas they link to from **other** categories sit around the edge in their own colours, so you can see where a field borrows from its neighbours.

- **Drag** any node to move it, and drag the background to pan.
- **Hold Ctrl (or ⌘) and scroll** to zoom, or use the **+** and **−** buttons. **Fit** brings the whole network back into view.
- **Click a node** to see its links in a card on the side. From there you can open the cheat sheet, centre the view on it, or jump to any of its partners.
- **Picking a sheet of this category also narrows the cards below the network to it**, marked **You are here**, so you can look at just that sheet and what surrounds it. The bar at the top says **Only** and its name. Press **Esc** (or click the empty background, or the **×**) to deselect it and see every card again.
- **Double click** a node to open its cheat sheet.
- **The legend** under the network names the colours. Hover a category to light it up, click it to keep it lit.
- **Expand** opens the network full-window for serious exploring. Press **Esc** to close it.

Not a fan of graphs? **Hide** turns the big networks off, and the site remembers that too. A **Show** button brings them back any time.

## Where two sheets meet

Every line between two sheets has a story, and you can read it. **Click any line on any map**: in the big networks, in a card's small graph, on a roadmap's network or in the strip on a cheat sheet. In a sheet's card, the **↔** next to each partner does the same. A window opens with the two side by side:

- **Best pairs:** entries of the two sheets side by side that show how they relate, whether or not they name each other, like Databricks' **MERGE INTO** beside the CDC sheet's **Delta Lake CDC MERGE**. Each pair says how strong it is: **Direct counterpart**, **Closely tied** or **Related**. They are picked for what they tell you about the link, not just for being alike, so shared ground every sheet has (security, logging) stays out, and a link shows a handful of good pairs rather than a long list.
- **Where they name each other:** the actual table rows where one sheet names the other, like the **RAG Chain** row in LangChain or the **Hybrid RAG** row in RAG. This is why the map links them. Each row links straight to its place in the sheet.
- **Explain this link:** a short AI explanation of how the two fit together. Which part of the idea each piece of the tool handles, one real case walked through step by step, what the tool still leaves up to you, and which rows to read next. It uses your usual [Explain](ai-explanations.md) allowance.

A pair that uses the same name on both sides (Vacuum in each sheet) is tagged **Same term in both**: you see what the idea says about it next to what the tool says. The best pairs are also drawn side by side, the concept sheet on the left and the tool on the right: a bigger dot is closer in meaning, a thicker line a stronger pair, a dashed line the same term in both, clicking a dot shows just its pairs, clicking a line picks that one pair, and a double click opens the row. Every pair has **Explain this pair**: whether the two rows are really the same thing, then the idea behind it and how the tool does it.

**Getting back is always one step.** Your browser's **Back** button (or the window's own **Back** button, or Esc) closes it and leaves you exactly where you were, card and all. The window has its own address, so you can share a link to it too. And when you open a cheat sheet from a map and press Back, the map comes back with that sheet still selected.

**Jump straight to the row.** Click a sheet's name in a pair (or in the window's title) and the cheat sheet opens with that row first, right under the table's header, so you can keep reading around it. Back brings you to the window again.

A free sheet shows every row. On a paid sheet you see the rows its own page already shows everyone, and the rest are named by section until you have a plan that includes it. A locked row in a pair has its own **Unlock** button, which goes straight to the plan that opens that sheet. **Explain this pair** needs both rows, so when one is locked for you the button says which plan it needs and takes you to the pricing page. On the main page's category network, a line joins two whole categories: click it to see why they're linked, and the reasons listed there open the same window for the sheets behind them.

## Explore one sheet at a time

On the main page the explorer opens by itself on one sheet, with **everything linked to it**: a concept's tools, a tool's concepts. Pick another concept or tool (or type its name in the search box) and it centres on that. Click any of its partners to explore it next: every click re-centres the view, and the sheets you visited stay listed above it, so you can go back. Switch to **Graph** and you walk it as a network instead, with each partner's own best links around it; click a line there to see where the two sheets meet.

## The Checklists tab

At the top of Concept Maps, two tabs switch between **Cheat Sheets** (everything above) and **Checklists**. The Checklists tab links **checklists that do the same job** in different roles, like a backend developer and a DevOps engineer both getting a service ready for production.

How it is made, from the bottom up:

1. Each checklist is compared with every other one by **what it says**: its moments and every check, with the line under each. It is linked to the closest ones, in its own roadmap and in every other.
2. Inside each pair of linked checklists, every check is matched to **its closest check** on the other side, so you can see exactly where the two overlap.
3. A roadmap counts all its checklists together, so two roadmaps are linked when their checklists are close as a whole. That is the network you see first: one node per roadmap, a thicker line for closer roadmaps.

So the roadmap network is the way in, and the checklists and checks are the point: borrow a check you did not have from a role that does the same job, or find a checklist your own roadmap does not have.

- **Hover a line** to see the checklist pairs that join the two roadmaps.
- **Click a roadmap** to see its card, and **double click** it (or Ctrl+click, ⌘ on a Mac, or **Open its checklist map** in its card) to go one level down, to **its own checklist map**: the roadmap's checklists and the most similar checklists from other roles around them, coloured by roadmap. There, click a checklist to see its card with the ones most like it, and double click it (or Ctrl+click) to open the checklist. Under that network, every checklist of the roadmap has a card with its closest checklists in other roles, as a small network or, with **Text**, as a list, just like the cards on a category map.
- On a checklist map, **click a line** (or the ↔ beside a similar checklist) to see **where the two checklists meet**, below.
- **The search box** works as on the Cheat Sheets tab: in the network's head and again as a row under the switches, the two kept in step. Type part of a checklist name and the network keeps what holds a match lit, while a list offers the matching checklists and roadmap maps. Pick a checklist to open its roadmap's map with it selected.
- **Explore one checklist at a time** under the network: it opens by itself on a checklist with its closest checklists, from its own roadmap and others. Click one to explore it next; the checklists you visited stay listed above it, so you can go back. **Graph** shows them as a network.
- Then **the checklists most roles share** (the ones the most other roles have among their closest), the closest pairs of roadmaps, and every roadmap with checklists by area, each leading to its map.
- On a roadmap's map, picking a checklist in the network narrows the cards to it, with an **Only** chip to see them all again. Each card has the same buttons as a sheet's: flip it to a list or a graph, **Share** it, or **explore it** in the explorer.

### Where two checklists meet

A line between two checklists opens a window like the one for two sheets, with the **checks of each that do the same job**, closest first.

- **The picture:** each dot is a check, the first checklist on the left and the second on the right, and a line joins a pair. A bigger dot is a closer match and a thicker line a closer pair. Click a dot for its pairs or a line for that one pair; a double click opens the check.
- **How they are matched:** every check is read with the line under it and matched to its closest check on the other side. Only matches close enough to be the same job are kept, so two checklists can share the subject but no single check, and then the window says so.
- **Each pair** shows the check on each side: its moment, the check, why it matters and how to verify it. A checklist you can't open yet keeps its checks hidden, with a way to get Pro.
- **Explain this pair** says what the step is in both, what you do differently in each, and how you know it is done. **Explain this link**, at the top of the window, says what the two checklists share, where they part, and when you need both.

Each checklist also ends with its own **Related checklists** map, from any roadmap, with a link to its card on the Checklist map. More in **[Checklists](checklists.md)**.

## Share any view

Every network, card and explorer view has a **Share** button. It copies a link that opens exactly what you're looking at: the network with the same sheet selected, one card drawn as a graph, or the explorer centred on a sheet.

## On roadmaps and cheat sheets too

You don't have to visit the maps to use them:

- **On a cheat sheet**, the strip under the title names its partners and shows them as a small network right there, every node a link.
- **On a roadmap**, every step has a **Map** button that does the same for that step, and **This roadmap as a network** shows the whole roadmap as one network: its steps coloured by section, the links between them, and the outside sheets that tie several steps together. Click a step's node and **Go to step** takes you straight to it. **On the Concept Maps** beside it opens the roadmap's own map, with a card per sheet.

## XP for exploring

Signed in, the maps earn XP in two ways:

- **Time:** **1 XP for every active minute** on a Concept Maps page, the same as reading a cheat sheet. It only counts while you're really on the page, pausing when you switch tabs or step away.
- **New sheets:** your first deliberate look at a sheet on a map earns a bonus: picking its node in a network, centring the explorer on it, or opening its graph on a card or a roadmap step. Each sheet pays once, up to a daily limit, and you'll see a small **+1 XP** where you earned it. Explore enough different sheets and you reach milestones, from **First steps** to **Atlas**, each worth a bonus.

Exploring counts toward your **[streak](streaks.md)** too: **10 active minutes** on the maps in a day earns that day's streak point, just like reading cheat sheets or clearing a flashcard session.

Your progress lives in two places:

- **[Stats](stats.md)** has a **Concept Maps** tab: how many sheets you've explored, your time on the maps, how much of each category's map you've covered (concepts and tools separately), and how far you are from the next milestone.
- Your **[Dashboard](dashboard.md)** shows the headline numbers and where you've explored most.

## Free for everyone

The maps are free to explore on every plan, signed in or not. The cheat sheets they link to keep their own plan, so a sheet you open from a map works exactly as it does anywhere else. Click a sheet you don't have yet and its card tells you what's inside (its tables, concepts, flashcards and practice questions) and which plan opens it; a free sheet is marked **Free**.

---

← Back to the [guides](README.md) · Read about **[Cheat Sheets](cheat-sheets.md)** and **[Roadmaps](roadmaps.md)**
