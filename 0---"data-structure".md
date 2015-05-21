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
- artist key image (not displayed on single artist page but on artists page)   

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
5. gallery

pages 1, 2 & 3 all repurpose exhibition infos   

###page 5 
- not entirely static
- ability to change opening and closing hours
- ability to change names, title and e-mail adresses 
- ability to add "gallery is currently closed from ... to ..." (holidays)

##Structure & style mockup webiste
http://www.rodolpho.virgilejanssen.com - home page & current   
http://www.rodolpho.virgilejanssen.com/exhibition.php - past : exhibition key image for current & previous year  
http://www.rodolpho.virgilejanssen.com/upcoming.php - upcoming : no exhibition key image. Link to something ?  
http://www.rodolpho.virgilejanssen.com/single_exhibition.php - single exhibition   
http://www.rodolpho.virgilejanssen.com/group_exhibtion.php - group exhibition  
http://www.rodolpho.virgilejanssen.com/artists.php - artists : displays all artists with artist key image   
http://www.rodolpho.virgilejanssen.com/david_adamo.php - single artist   
http://www.rodolpho.virgilejanssen.com/about.php - gallery    