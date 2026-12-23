# Krova
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/2db62afc-ac9c-4c10-9c18-6a0a787ed581" /> **app image**


An app to keep your windows dekstop organised,
made by me(and claude code)


## what is

Its free , offline with no sign up or cookies thingy on website - https://naitiklearn.github.io/krova/

it lets you organise , make custom zones , manage workspaces and much more . 
you can pretty much organise your tabs any how.

there are features like focus mode , switch to different tabs using keyboart shortcuts, krova handles the positioning automatically

## why I made this 

So I was doomscrollin x and saw someone created something like this to manage your mac workspaces  ofc available only for mac + paid . So I thought to bless windows users .

<img width="997" height="1020" alt="image" src="https://github.com/user-attachments/assets/6c73abec-6882-413b-9f3f-153baee7a91b" /> **app image**


## AI usage
its made by claude code fully, but I still had to fix many things and debugg and test each feature myself , there are still some known bugs like , sometime it doesnt tile some tabs , it may work kinda slow if you have a potato laptop.
, ill fix all these in v2 , trust .

## tech stack
- Rust
- tauri 2
- vite
-TypeScript

##few known bugs -
1- <img width="467" height="542" alt="image" src="https://github.com/user-attachments/assets/fd2984ad-98fe-4b3d-aee3-8128e9210355" />
the notch has some white border which looks kinda odd.
2- it may not tile the a app which is running by admin rights


##  run locally
1. clone the repo
```
git clone https://github.com/nAItiklearn/krova.git
cd krova
```
2. install dependencies
```
npm ci --prefix ui
```
3. start application
```
npx -y @tauri-apps/cli@2 dev
```
