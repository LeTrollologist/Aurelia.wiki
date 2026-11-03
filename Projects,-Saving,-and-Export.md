<html>
<body>
<!--StartFragment--><html><head></head><body><div><div></div><div><div><h1><span>Projects, Saving, and Export</span></h1><p><span><span>Keep the editable source. Deliver the image you need.</span></span></p><p><span>Aurelia is designed around a native project format that preserves the structure of your artwork, alongside export options for sharing, publishing, and distributing finished work.</span></p><h2><span>Native Project Format</span></h2><p><span>Aurelia uses the </span><code><span>.aur</span></code><span> extension for its native project files.</span></p><p><span>Unlike flattened image formats, an Aurelia project preserves document information needed for continued editing, including its layer structure and supported document properties.</span></p><div><div>
Property | Details
-- | --
Extension | .aur
Format | Versioned compressed binary archive
Current format generation | AUR v2
Legacy compatibility | Hollow Canvas .hcv v2–v5
Serialization crate | aurelia-io

</div></div><p><span>For important legacy projects, retain an untouched backup before migrating.</span></p><p><span><span>Recommended migration procedure:</span></span></p><ol><li><div><div><p><span>Make a copy of the original </span><code><span>.hcv</span></code><span> file.</span></p></div></div></li><li><div><div><p><span>Open the copy in Aurelia.</span></p></div></div></li><li><div><div><p><span>Review the document and its layers.</span></p></div></div></li><li><div><div><p><span>Save the migrated project as </span><code><span>.aur</span></code><span>.</span></p></div></div></li><li><div><div><p><span>Reopen the new project to verify its contents.</span></p></div></div></li></ol><p><span>Do not manually rename </span><code><span>.hcv</span></code><span> files to </span><code><span>.aur</span></code><span>. Let Aurelia perform the conversion.</span></p><h2><span>Recommended File Organization</span></h2><p><span>For larger projects, keeping editable documents separate from exported artwork makes revisions easier.</span></p><p><span>Example:</span></p><div><div><pre dir="ltr"><code>Artwork/
├── Project/
│   ├── character-study.aur
│   └── character-study-backup.aur
│
├── Exports/
│   ├── character-study.png
│   ├── character-study.webp
│   └── character-study-preview.jpg
│
└── References/
    ├── palette.png
    └── anatomy-reference.jpg</code></pre></div></div><h2><span>Best Practices</span></h2><ul><li><div><div><p><span>Keep native </span><code><span>.aur</span></code><span> files as your editable source.</span></p></div></div></li><li><div><div><p><span>Export separate copies for distribution.</span></p></div></div></li><li><div><div><p><span>Save before applying complex transformations.</span></p></div></div></li><li><div><div><p><span>Maintain backups of important projects.</span></p></div></div></li><li><div><div><p><span>Verify migrated legacy documents before removing their originals.</span></p></div></div></li><li><div><div><p><span>Do not rely exclusively on autosave for important work.</span></p></div></div></li></ul><div></div><h2><span>Related Documentation</span></h2><ul><li><div><div><p><span>[</span><span>[Start Here]]</span></p></div></div></li><li><div><div><p><span>[</span><span>[Installation]]</span></p></div></div></li><li><div><div><p><span>[</span><span>[Workspace Overview]]</span></p></div></div></li><li><div><div><p><span>[</span><span>[Layers and Compositing]]</span></p></div></div></li><li><div><div><p><span>[</span><span>[Animation Timeline]]</span></p></div></div></li><li><div><div><p><span>[</span><span>[Project File Format]]</span></p></div></div></li><li><div><div><p><span>[</span><span>[Command Line Reference]]</span></p></div></div></li><li><div><div><p><span>[</span><span>[Troubleshooting]]</span></p></div></div></li></ul><div></div></div></div></div><div></div></body></html><!--EndFragment-->
</body>
</html>