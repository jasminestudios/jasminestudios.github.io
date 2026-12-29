# Geek Browser — Keys & Commands

[← Geek Browser](/geek-browser/)

## Introduction
Geek Browser is a full-screen browser for iPad that you drive from the keyboard, Vim-style, with AI that works on the page. This page lists the default keys and the commands of version 2.0. Every key can be changed in Settings › Keyboard, a command can have more than one key, and a website can have keys of its own.

The bar along the bottom of the window shows the keys for the mode you are in; <kbd>?</kbd> or <kbd>⌘/</kbd> hides it, and so does the × at its end.

  ![Geek Browser](/geek-browser/img/01-link-hints.jpg)

## Key bindings
### Scrolling
| Key | What it does |
|:--|:--|
| <kbd>j</kbd> / <kbd>k</kbd> | Scroll down / up |
| <kbd>h</kbd> / <kbd>l</kbd> | Scroll left / right |
| <kbd>d</kbd> / <kbd>u</kbd> | Half a page down / up |
| <kbd>⌃F</kbd> / <kbd>⌃B</kbd>, <kbd>space</kbd> / <kbd>⇧space</kbd> | A page down / up |
| <kbd>g</kbd> <kbd>g</kbd> / <kbd>⇧G</kbd> | Top / bottom of the page |
| <kbd>m</kbd> / <kbd>⇧Y</kbd> | Zoom in / back to 100% |
| <kbd>⌘=</kbd> / <kbd>⌘-</kbd> / <kbd>⌘0</kbd> | Larger text / smaller / default |
| <kbd>/</kbd> or <kbd>⌘F</kbd> | Find in the page; <kbd>n</kbd> / <kbd>⇧N</kbd> step through the matches |

### Links
| Key | What it does |
|:--|:--|
| <kbd>f</kbd> | Label every link; type the label to open it |
| <kbd>⇧F</kbd> | The same, opening in a new tab |
| <kbd>n</kbd> / <kbd>⇧N</kbd>, <kbd>tab</kbd> / <kbd>⇧tab</kbd> | Next / previous link |
| <kbd>return</kbd> / <kbd>⌘return</kbd> | Open the link / open it in a background tab |
| <kbd>a</kbd> / <kbd>s</kbd> / <kbd>⇧S</kbd> | Click what is under the pointer / in a new tab / in a private tab |
| <kbd>i</kbd> | Focus the first text field |

### Going places
| Key | What it does |
|:--|:--|
| <kbd>o</kbd> or <kbd>⌘L</kbd> | Address bar |
| <kbd>⌘E</kbd> | Ask AI |
| <kbd>:</kbd> | Command palette |
| <kbd>⇧H</kbd> or <kbd>b</kbd> / <kbd>⇧L</kbd> | Back / forward |
| <kbd>r</kbd> or <kbd>⌘R</kbd> | Reload |
| <kbd>g</kbd> <kbd>u</kbd> / <kbd>g</kbd> <kbd>⇧U</kbd> | Up one level in the address / to the site's root |
| <kbd>y</kbd> <kbd>y</kbd> | Copy the address |
| <kbd>esc</kbd> or <kbd>`</kbd> | Back to Normal mode |

### Tabs
| Key | What it does |
|:--|:--|
| <kbd>t</kbd> or <kbd>⌘T</kbd> | New tab |
| <kbd>x</kbd> or <kbd>⌘W</kbd> | Close tab |
| <kbd>⇧Z</kbd> or <kbd>⌘Z</kbd> | Reopen the closed tab |
| <kbd>q</kbd> / <kbd>w</kbd>, <kbd>⌘⇧[</kbd> / <kbd>⌘⇧]</kbd> | Previous / next tab |
| <kbd>⌘1</kbd> … <kbd>⌘9</kbd> | Tab 1 … 9 |
| <kbd>g</kbd> <kbd>0</kbd> / <kbd>g</kbd> <kbd>$</kbd> | First / last tab |
| <kbd><</kbd> <kbd><</kbd> / <kbd>></kbd> <kbd>></kbd> | Move the tab left / right |
| <kbd>y</kbd> <kbd>t</kbd> | Duplicate the tab |
| <kbd>g</kbd> <kbd>w</kbd> | List the tab groups; <kbd>g</kbd> <kbd>]</kbd> / <kbd>g</kbd> <kbd>[</kbd> next / previous group |
| <kbd>⌘B</kbd> / <kbd>⌘Y</kbd> | Show tabs / history |
| <kbd>⌘M</kbd> | Private mode on or off |
| <kbd>⌘N</kbd> | New window |
| <kbd>⌘⌥1</kbd> … <kbd>⌘⌥9</kbd> | Bookmark 1 … 9 |
| <kbd>⌘,</kbd> | Settings |

## Links
<kbd>f</kbd> puts a label on every link, button and field on screen. Type the label and it opens; <kbd>⇧F</kbd> opens it in a new tab. <kbd>n</kbd> and <kbd>⇧N</kbd> move the highlight link by link, and <kbd>return</kbd> opens the highlighted one. The labels work the way Vimlike's do, and Settings › Links chooses letters or numbers and which characters are used.

## Visual mode
<kbd>v</kbd> selects text with Vim motions, <kbd>⇧V</kbd> whole lines. Inside the mode:

| Key | What it does |
|:--|:--|
| <kbd>h</kbd> <kbd>l</kbd> / <kbd>k</kbd> <kbd>j</kbd> | A character / a line |
| <kbd>w</kbd> <kbd>b</kbd> <kbd>e</kbd> | Next word, previous word, end of word |
| <kbd>(</kbd> <kbd>)</kbd> / <kbd>{</kbd> <kbd>}</kbd> | A sentence / a paragraph back and forward |
| <kbd>0</kbd> <kbd>$</kbd> | Start / end of the line |
| <kbd>f</kbd><i>x</i> <kbd>t</kbd><i>x</i>, <kbd>;</kbd> <kbd>,</kbd> | To the next <i>x</i> on the line, and repeat |
| <kbd>/</kbd> | To a match anywhere on the page |
| <kbd>o</kbd> | Swap which end of the selection moves |
| <kbd>y</kbd> | Copy and leave |
| <kbd>:</kbd> | Hand the selection to AI |
| <kbd>esc</kbd> | Leave |

  ![Visual mode](/geek-browser/img/10-visual-mode.jpg)

## AI
<kbd>⌘E</kbd> opens a bar where you ask about the page in your own words; <kbd>return</kbd> sends the question. The conversation is in a window at the side of the page. While a task runs the window folds into a small card at the bottom that shows its progress; tap the card to open it again. Settings › AI chooses the provider: Apple Intelligence with no key (iPadOS 27 on a supported iPad), or your own key for Claude, OpenAI, Gemini or DeepSeek. Before anything is sent to a provider for the first time, the app names it and asks.

| Key | What it does |
|:--|:--|
| <kbd>⌘E</kbd> | Open the bar, or the conversation if this tab has one; with a question typed, move it to the window |
| <kbd>return</kbd> / <kbd>⇧return</kbd> | Send the question / new line |
| <kbd>tab</kbd> | Complete a <code>:command</code> |
| <kbd>@</kbd> | Bring another open tab into the question |
| <kbd>return</kbd> on an empty field | Allow what AI asks approval for |
| <kbd>⌃←</kbd> / <kbd>⌃→</kbd> | Move the window left / right |
| <kbd>esc</kbd> | Stop the task, or close the window |

  ![AI](/geek-browser/img/14-ai-window.jpg)

## Commands
<kbd>:</kbd> opens the command palette. It lists every command with its key as you type, and your saved AI commands come first. The same commands work in the AI window.

  ![Commands](/geek-browser/img/02-command-palette.jpg)

### Browser
| Command | What it does |
|:--|:--|
| <code>:open &lt;url&gt;</code> | Open a page in this tab |
| <code>:search &lt;words&gt;</code> | Search the web |
| <code>:tab list &#124; new &#124; open n &#124; close n</code> | List or change tabs |
| <code>:tabmove +1 &#124; -1 &#124; n &#124; $</code> | Move this tab |
| <code>:group [name &#124; save &#124; new &#124; move &#124; delete name]</code> | Switch this window to another tab group |
| <code>:set &lt;option&gt;=&lt;value&gt;, :get &lt;option&gt;</code> | Change or read a setting, such as <code>:set darkmode=true</code> |
| <code>:adblock [off &#124; on]</code> | What is blocked here; allow or block ads on this site |
| <code>:source, :headers, :cookies</code> | The page's HTML, HTTP headers, cookies |
| <code>:javascript &lt;code&gt;</code> | Run JavaScript on the page |
| <code>:ping &lt;host&gt;, :ifconfig</code> | Ping a host; show the network addresses |
| <code>:version</code> | The app's version |

### AI
| Command | What it does |
|:--|:--|
| <code>:compare [@tab …]</code> | Compare this page with other tabs |
| <code>:digest</code> | Summarize every open tab in one report |
| <code>:tidy</code> | Close duplicate and empty tabs |
| <code>:save &lt;shortcut&gt;, :cmds</code> | Save the last request as a command; list saved commands |
| <code>:new, :clear, :retry, :copy</code> | Start over, clear, run again, copy the answer |
| <code>:chats [n &#124; clear]</code> | Saved conversations |
| <code>:export</code> | Open the conversation as a report |
| <code>:model [provider]</code> | Switch the model for this conversation |
| <code>:cost</code> | Tokens and money spent |
| <code>:memory, :remember &lt;note&gt;, :forget</code> | What is remembered about this site |
| <code>:allow, :ask, :deny [group]</code> | What the AI may do without asking |
| <code>:help</code> | List these commands |

### Site keys
| Command | What it does |
|:--|:--|
| <code>:keys</code> | Have the AI suggest keys for this site |
| <code>:clean</code> | Hide ads and clutter on this page |
| <code>:repair</code> | Find these keys' targets again after the site changed |

## Site packs
A site pack is one signed file that gives a website its own keys and sometimes hides what gets in the way. Packs come from Vimlike's catalogue, contain no JavaScript, and are verified every time they are used. The button at the right end of the address field shows the pack for the site you are on; <kbd>g</kbd> <kbd>k</kbd> gives a key to something on the page. Settings › Websites holds your own keys, scripts and CSS per site, and imports settings exported from Vimlike.

## Downloads
Once you have downloaded something, a downloads button appears in the toolbar. It shows how far each file is; from its list you can stop or retry a download, open the file, or show it in the Files app.

## Contact
Questions, problems and requests: [support@jasminestudios.net](mailto:support@jasminestudios.net). See also the [privacy policy](/geek-browser/privacy).

---
<sub>English | [Korean](/kr/geek-browser/help)</sub>
