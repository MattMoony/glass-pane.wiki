> [!NOTE]
> The frontend was composed with [Vue.js](https://vuejs.org/) (and [Vite](https://vitejs.dev/)) as its framework. Everything's written in TypeScript.

# Pages

So rn there are essentially 6 (real) pages as you can also see in [`router.ts`](https://github.com/MattMoony/glass-pane/blob/master/web/src/router/index.ts).

## `/` - Landing

This is sort of the main page. Right now it consists solely of a large search bar that you can use to query the backend for organizations and people - upon clicking on a search result, you're taken to a page where you can see more details about the organ you selected.

![Landing](https://raw.githubusercontent.com/MattMoony/glass-pane/master/images/landing.png)

## `/p/:pid` - Person

Here you can see detailed information on a person - i.e. their bio, their links, their network, etc.

![Person](https://raw.githubusercontent.com/MattMoony/glass-pane/master/images/person.png)

If you're authorized, you can also edit the person.

![Edit person](https://raw.githubusercontent.com/MattMoony/glass-pane/master/images/edit-person.png)

There's another page for creating a new person - just `/p`. However, you have to be logged in to use it.

![New person](https://raw.githubusercontent.com/MattMoony/glass-pane/master/images/new-person.png)

## `/o/:oid` - Organization

Same as the person page only for organizations.

![Organization](https://raw.githubusercontent.com/MattMoony/glass-pane/master/images/organization.png)

Once again, if you're authorized, you can also edit the organization.

![Edit organization](https://raw.githubusercontent.com/MattMoony/glass-pane/master/images/edit-organziation.png)

There's also another page for creating a new organization - just `/o`. However, you also have to be logged in to use this.

![New organization](https://raw.githubusercontent.com/MattMoony/glass-pane/master/images/new-organization.png)

## `/login` - Login

The login page - pretty self-explanatory.

![Login](https://raw.githubusercontent.com/MattMoony/glass-pane/master/images/login.png)

## `/playground` - Testing page

This page literally only has the purpose of me messing about with new components to test them.

