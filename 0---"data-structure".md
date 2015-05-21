## Needed items for the **back-end**
two main types of data need to be manipulated and augmentend in the website's back-end

1. Exhibitions
2. Artists 

### Exhibitions
required fields:
- Artist name (always the h1 of exhibitions)
     - If group show, name of the show = h1 of exhibition
- Period of the exhibition = date from - to
- exhibition key image
- exhibition views (photographs of the installation) - upload
- images (from A.L.) with metadata (from A.L.) 
- link to artist page (dynamic / automatic) 
    - Not if group show
optional fields:
- 'wysiwyg' exhibition text
- name / title of exhibition
- artist list (if group show) with link to artist page (only artists represented by gallery)
- press release upload / download
- field for iframe code (youtube or vimeo)

### Artists
required fields:
- artist name (from A.L.)
- images (from A.L.) with metadata (from A.L.) 
optional fields:
- 'wysiwyg' info text
- <del>'wysiwyg' bio text </del>
- list of exhibition 'involving' the artist (dynamic / automatic link)
- downloadable .PDF (bio and/or other)
- field for iframe code (youtube or vimeo)  

## Views of the data **front-end**
list of pages on the front-end:

1. current
2. past
3. upcoming
4. artists
5. about

pages 1, 2 & 3 all repurpose exhibition infos
page 5 is static, need to decide if we give dynamic abilities to this page in the back-end.

Structure & style mockup webiste
http://www.rodolpho.virgilejanssen.com - home page & current 