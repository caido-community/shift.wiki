yo,

so if you want to get started with shift, you'll first need to purchase the product. you can do this via the link we sent you in your email when you got bumped from the waitlist. 

if you don't know how to set up caido, [please see this guide.](https://docs.caido.io/guides/user_guide/installation.html)

## already purchased

ok, so if you've already purchased through the stripe link, you should have gotten an email like this:

<img width="385" alt="image" src="https://github.com/user-attachments/assets/4085c3f2-0953-4f6b-90cb-b84fbff1f84b" />

this will have your API key in it. you can log in to the admin portal for shift here: https://api.shiftplugin.com/static/user_portal.html

## installing shift into Caido

now that you've got your API key, go ahead and boot up Caido. click `Plugins` -> `Community Store` -> `Install` (shift's row).

<img width="723" alt="image" src="https://github.com/user-attachments/assets/2bcb2a1a-2c59-4472-9a98-e36549cd6559" />

## setting up shift

ok, last step. now simply navigate to the shift plugin menu and configure the API key in the box. you'll then be automatically navigated to the tutorial page.


<img width="813" alt="image" src="https://github.com/user-attachments/assets/8c9dc9c9-3c55-4a2b-a8f5-19f902bada13" />

shift is now configured! from here, you can try a couple of commands like:
> add an M&R rule to change false to true

> make a request to example.com

> show me requests that have the .js extension

but shift really comes alive when you highlight text in a replay tab and ask it to make a modification, so don't forget about that use-case as well, and be sure to thoroughly read the tutorial and below use-cases!

## use cases

### creation of HTTP request body from JS code
From a replay tab: 

_paste in a snippet of js code and prompt_:
> generate this request body

### dynamic generation of M&R rules

_selects a JSON element like_ `"admin":False`

> generate an M&R rule to make this true

### natural language → HTTPQL

> Search for all .js files that have `isAdmin` in the response

### AI-supplemented memory of IDs, keys, etc

_select some text such as_ `"userId":"123"` & `<ctrl/cmd>+<shift>+M`

<img width="105" alt="image" src="https://github.com/user-attachments/assets/6bb42177-a4b4-4893-8320-31ecd35413df" />

the ai now knows your userId and can auto-populate it into requests. memory can be modified in the shift settings tab.

### automatic AI Replay tab renaming

configured in the shift settings tab, this feature allows you to provide the AI a naming convention for your replay tabs.