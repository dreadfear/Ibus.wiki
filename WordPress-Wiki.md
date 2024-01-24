# Tạo theme
tạo theme global như layout master xài cho tất cả
# Tạo Custom field
![image](https://user-images.githubusercontent.com/46348001/185336135-447329f9-fa3d-4966-a5c1-5427590dc5dd.png)
Chọn Location vị trí tất cả các page nếu là global
![image](https://user-images.githubusercontent.com/46348001/185336376-adcf33d2-42e0-4154-8a08-405757d23811.png)
# Tạo vị trí menu
![image](https://user-images.githubusercontent.com/46348001/185353927-3a0ca294-4f1d-4861-aea4-47f139f7fdff.png)

# Root Taxonomy Url
`$root_taxonomy = get_id_language(16, 'category-project-category');`
`<?php echo get_term_link($root_taxonomy) ?>`

# Show right Taxonomy breacrumb 

![Title Breadcrumb Taxonomy](https://github.com/dreadfear/Ibus/assets/46348001/dca22553-2d6e-45a3-bddd-478148d71377)

# Menu walker not show current active custom taxonomy  Turn off 
'hierarchical' => false,
# Module Pager show black page
![image](https://github.com/dreadfear/Ibus/assets/46348001/e73190bc-1688-4e3a-a007-05379fa84322)

