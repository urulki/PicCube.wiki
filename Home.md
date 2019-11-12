Welcome to the PicCube wiki!

I'll Explain and show how it work (as it is a WIP it work in unity editor only).

![](https://image.noelshack.com/fichiers/2019/46/2/1573555405-gamemanagerexplonation.png)

Here you can see how the code is done

Firstly we will look the variables : 

- Sprite To Redraw -> The image entry you will put the reference of the image that you want to interpolate.
- Cube -> The cube prefab used as pixels in our interpolation.
- Target Material -> The material preset to apply on the cubes' instances.
- Handler -> The GameObject which we want as parent for all the cubes' instances. (For clean scene hierarchy)
- Greys -> List of Greyscale of each pixels of the entry sprite. (Debug)


![](https://image.noelshack.com/fichiers/2019/46/2/1573555397-first-code-part.png)

In the start's method we do several things : 

- Firstly we extract the texture of the entry image.
- Then we get the width and height from the texture.
- Finally we call the Cube generation's method.

The cube generation method : 

- We create 2 GameObjects : one for the front, one for the back.
- We call the Setup method for each


![](https://image.noelshack.com/fichiers/2019/46/2/1573555405-second-code-part.png)

The Setup method : 

- This method take 6 arguments : 
1. The GameObject to modify.
2. The x position of the pixel to check.
3. The y position of the pixel to check.
4. The material preset to apply on the given GameObject.
5. The Texture of which we'll get the pixels.
6. The bool telling if the GameObject is in font or in back.

- We assign the material preset to the given GameObject.
- We get then apply the color of the current checked pixel on  the given GameObject.
- We calculate the Grey value of the current pixel.
- We modify the z Position value of the GameObject depending on the grey value of the pixel (positively if it's in front and negatively if it's in back)
- We add the displacement value to the list of Grey values

![](https://image.noelshack.com/fichiers/2019/46/2/1573555405-2dview.png) ![](https://image.noelshack.com/fichiers/2019/46/2/1573555405-persview.png)

As you can see we have the extact same image in 2D view and some volume in 3D view.