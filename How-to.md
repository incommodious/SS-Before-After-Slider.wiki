# Warning
I'm not a programmer, I just edited the code to make it work for my application. It's always biased to the left-hand side, and I don't know how most of it works. Refer to https://www.w3schools.com/howto/tryit.asp?filename=tryhow_js_image_compare for the original code.

# Prereqs
* Squarespace Business or Commerce plan which allows for JavaScript embeds. (next time I'm just going with Wix..)
* Size of images:
> * Both before and after pictures should have the same overall dimensions.
> * Pixel count for x and y will also be useful in later steps.

***
# Step 1 - Upload your images to Squarespace and copy links
1. Download "Slider Icon.png" from Github repo.
2. In Squarespace (doesn't matter which page): Design -> Custom CSS
3. Manage Custom Files (bottom left).
4. Select "Add images or fonts." and upload the Slider Icon.png and your before and after images.
5. Once uploaded, click on the name of item to insert have its link inserted into the custom CSS window.
6. You can either copy/paste all three of these links to a separate file to use later or just keep this window open.
7. Delete all CSS text before saving.
>![Screen Shot 2023-01-08 at 8 42 26 PM](https://user-images.githubusercontent.com/21326328/211233628-5427c80b-5897-4866-b942-a3ecca5d5064.png)

***
# Step 2 - Edit the code to add your images
1. Download SS-Before-After-Slider.txt
2. Open in favorite text editor.
3. Update URLs with the URLs copied from Step 1.
> a. Slider: line 35
>>![Screen Shot 2023-01-08 at 9 00 00 PM](https://user-images.githubusercontent.com/21326328/211234535-3a0743ac-134b-41f9-912a-66e651a46fc6.png)
> b. Right Image: line 133
>>![Screen Shot 2023-01-08 at 9 04 36 PM](https://user-images.githubusercontent.com/21326328/211234954-0ef48ad5-11f0-425b-8b15-b2d1834fef9c.png)
> c. Left Image: line 138
>>![Screen Shot 2023-01-08 at 9 04 55 PM](https://user-images.githubusercontent.com/21326328/211234920-67c35b89-3ed0-4415-9b5f-5e5b0c57b9fe.png)
4. Change horizontal and vertical pixel counts next to images on lines 133 and 138 to desired size (before and after picture sizes should match).
5. Change vertical pixel height on line 15
>![Screen Shot 2023-01-08 at 9 08 12 PM](https://user-images.githubusercontent.com/21326328/211235229-55635b6d-d66e-4643-a47d-09a3ccbee327.png)
6. Edit or remove body text on line 127
>![Screen Shot 2023-01-08 at 9 10 58 PM](https://user-images.githubusercontent.com/21326328/211235396-cffc1551-8fa1-49f3-b0b6-78139855eac1.png)
7. Optional: Edit slider settings to desired size and opacity, lines 36-41

***
# Step 3 - Add to Squarespace page
1. Add a Code Block to your Section.
>![Screen Shot 2023-01-08 at 9 18 05 PM](https://user-images.githubusercontent.com/21326328/211235969-e7d44332-5984-45fa-81bf-f15366632363.png)
2. Edit block, change Mode to HTML, toggle the Display Source Code to off, and paste in your edited code.
>![Screen Shot 2023-01-08 at 9 31 15 PM](https://user-images.githubusercontent.com/21326328/211236908-9a1c6815-8317-43ea-b3b5-553ff75e6b80.png)

***
# Step 4 - You're done!
You should have something like this after you save your page.
>![Screen Shot 2023-01-08 at 8 16 47 PM](https://user-images.githubusercontent.com/21326328/211236922-a13cbd40-911e-480b-83b7-66fe206c9219.png)





