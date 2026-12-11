# The importer and the rulebook reader

*From the [GC's Guide](GCs-Guide).*

<p>Both are optional, and both use your own copy of the rulebook. Nothing from the book ships with the system.</p>
<h2>The importer</h2>
<p>Run <strong>Import Book</strong> from hotbar slot 0, or <strong>Read my rulebook</strong> in the settings. Choose your PDF of the second printing. It's read in your browser, and it finds each compendium entry's own text, each class's portrait and the record sheet's logo. Item sheets then show the book's text under <em>From the book</em>, below the system's own description, and the Pockets table names its results.</p>
<p>The text and a copy of the PDF are saved in the Data folder, outside the system's folder. Foundry serves that folder, so anyone signed in to your Foundry could fetch them: keep them to your own table. <strong>Forget the text</strong> removes it.</p>
<p><picture><source media="(prefers-color-scheme: dark)" srcset="images/importer.dark.webp"><img src="images/importer.light.webp" alt="The rulebook importer before a PDF is chosen"></picture></p>
<h2>The rulebook reader</h2>
<p>The book on Game Control's banner opens the rulebook in Foundry's PDF viewer, with its outline and search. Choose which file it reads under <strong>Choose the rulebook PDF</strong> in the settings: copy one from your computer into the Data folder, or pick one already on the server. The importer sets it up too.</p>
<p>The book's own page references and its index become links that turn to the right page. An open reader follows the world's file on every GC's screen, and reopens after a reload.</p>
<p>Page numbers throughout the system are PDF page numbers of the second printing, 2 ahead of those printed on the page. A PDF with a different page count is warned about, since its pages may not line up.</p>