1. Projects built with vanilla JavaScript can feel slower than projects built with frameworks, because every navigation refreshes the whole page. 
A framework project, on the other hand, is a **Single Page Application (SPA)**. which is the index.html ,On the first request (the domain name), the browser gets the full website,
except when you use lazy loading (we will cover it later).

  ```bash
      Note: client side (browser html , css , js) server side (.net .. etc) communication between them via request and responce
      Note: request parts- method , url , headers (authorization , content type) , body , query parameters , route parameters 
      Note: response parts - status code , body , headers 
      Note: serverless means project without backend backend will be on firebase it will handle authuntication and all of that
      Note: framework i write my code in it and it has it's structure (it provides the main pakages that run the project) while the libraray i use it       in my code
      Note: Angular works in MVC architectural pattern (v) html , css  (c) controller ts , model (interfaces 3la 4kl 2l data 2li rag3ali
      Note: if u want to work with modules then when u create a project writ ng new x --no-standalone
      Note: main.ts is the entry point  the first component that angular will start with
      Note: we put in assets folder the static files like fonts or images (in src="assets/" we will write as we beside the assets due to the configurations of angular.json file 
   
  ```

```bash
 in ngmodule the decorator contains declarations u will put in it all the components that will be in this module , imports put in it all modules that u gonna use it in this module/component , providers[] put in it services that i'm gonna use it in this module , bootstrap [appcomponnet] put in it the first component that will gonna showed in this module 
```
3. To work with Angular, we have to install the `@angular/cli` package, which we use to create and run Angular projects. We install it with `npm` (Node Package Manager), a registry that contains all packages in all their versions.

   ```bash
   npm install -g @angular/cli
   ```

4. To install a package, we can download its files, use a CDN link, or use `npm`. To use `npm`, we have to install **Node.js** first.

   ```text
   Angular CLI -> npm -> Node.js
   ```

5. We use `npm` so we don't have to upload all the packages to GitHub. When someone downloads the project, they just run `npm install`, and it installs all the packages with the same versions we used.

   ```bash
   npm install
   ```

6. To check that Node.js and `npm` are installed, run:

   ```bash
   node -v
   npm -v
   ```

7. `npm init` creates a `package.json` file for a regular JavaScript project (not Angular). It asks for the project name and other details.

   Every package we install in the application is added to `package.json` under `dependencies`.

   `package-lock.json` records the exact version of every installed package, including the packages that they depend on.

8. Angular CLI creates a complete Angular project, with ready-made files and folders for components, services, routing, and more.

9. To install Angular CLI globally (for all projects, not for a specific project), run:

   ```bash
   npm install -g @angular/cli
   ```

10. To make sure it is installed, run:

   ```bash
   ng version
   ```

11. The building unit of Angular is the **component**.

9. To run Angular commands such as `ng serve`, we must be inside the Angular application folder, not its parent folder. We can also open VS Code directly from the application folder. (we use ng serve command bec we need compiler to convert from ts to js (compilation))

   To go from the parent folder into a child folder, use `cd` with the child folder name. To go back to the parent, use `cd ../` (each `../` goes up one level to the parent).

   ```bash
   cd app_1
   cd ../
   ```

10. The files and folders in the project root:

    - `node_modules`: contains all the installed packages. It is not uploaded to GitHub.
    - `.editorconfig`: settings for the code editor (VS Code).
    - `.gitignore`: lists the files that Git ignores when we upload the project to GitHub.
    - `angular.json`: uses `scripts` and `styles` (for Bootstrap). `styles.css` overrides them. We write the paths of the Bootstrap files in the project in `angular.json`, not in `index.html`.
    - `package.json`:
      - `dependencies`: the packages used by the application.
      - `devDependencies`: the packages used only in development, not in production, such as the TypeScript compiler and package (the browser understands JavaScript only,
         so TypeScript must be compiled).
      -`package-lock.json`: if i deleted then the libraries and packages will install (npm install) in the latest version :)
      -`tsconfig.json`: configuration for typescript like compiler options , compiler on save (`outDir`: Specifies where the compiled JavaScript
files will be saved)
      -`tsconfig.app.json`: configuration of typescript but in my project not general like ts config.json
      - `scripts`: shortcuts for commands. For example, we can write `npm start` instead of `ng serve`.

11. `index.html`: the best practice is to keep only the `<app-root>` tag inside it.

12. `main.ts`: the entry point of the Angular application.

13. `styles.css`: global styles shared by all components. For example, if we write a `.btn{}` class here, we can use it in any component.

14. When we create an Angular project `ng new NameOfApp`, it generates `src` -> `app` -> the app component by default.

15. Each component has four files: a `.css` file, an `.html` file, a `.ts` file, and a `.spec.ts` file (unit tests for the component).

16. A module is a container/parent for components . The App module consists of the app component

17. A module imports all the components that are used in this module, or in this component (if the component uses other components).

18. `index.html` contains only the selector of the app component.

19. To generate a component, run the command below. `--skip-tests` skips the `.spec.ts` file (the unit testing file).

    ```bash
    ng g c NameOfComponent --skip-tests
    ```

20. In `app.component.html`:

    - We write the basic structure of the application, such as the Navbar, the Footer, and the Router Outlet (don't forget to imports them in `app.component.ts`.
    - We use the selector of the Navbar component inside `app.component.html` so that it appears on the page.

    ```html
    <app-navbar></app-navbar>
    <router-outlet></router-outlet>
    <app-footer></app-footer>
    ```

21. `@x`: the word after the `@` is called a **decorator** (meta data), like `@Component`, `@NgModule`, and `@Injectable`.

22. In the `.ts` file, instead of `templateUrl` we can write `template:` and put the HTML between quotes `''`. The class that comes immediately after `@Component` is the component.

    ```typescript
    @Component({
      selector: 'app-navbar',
      template: '<h1>Navbar</h1>'
    })
    export class NavbarComponent { }
    ```

23. There is an Angular version of Bootstrap, like Bootstrap but built for Angular. To install it, run:

    ```bash
    ng add @ng-bootstrap/ng-bootstrap
    ```

24. If we make any change in the `angular.json` file, we have to restart the server (stop it and run `ng serve` again).

25. Path shortcuts:

    - `./` means the current folder, which is the folder that contains `angular.json` (for example `App_1`). We can also use it to go into a child folder, such as `./child`.
    - `../` means the parent folder of the current folder.

    ```bash
    cd ./App_1
    cd ../
    ```

27. **Binding** means linking the HTML with the TypeScript.(string interpolation , property , event, class , style , ngmodel)

    ### One-way binding

    - **String interpolation** (TS -> HTML): we write the value in the `.ts` file and display it in the HTML using `{{ }}`

      ```typescript
      string_1: string = 'Haneen Ehab';
      ```

      ```html
      <h1>{{ string_1 }}</h1>
      ```

    - **Property binding**: a normal `<img src="">` takes a fixed source, but `<img [src]="">` takes its value from a property in the `.ts` file. Practice it in the images component.

      ```html
      <img [src]="imageUrl" />
      ```
      
      ```typescript
      imageUrl:string ="../../assets/images/photo.jpg";
      ```
      `../ images to app ../ app to source`


    - **Class binding**:(Ts->html) we use it when we want to change the class according to a condition. (Fixed data or we can take the data from an API).

      ```html
      <div [class]="active == true ? 'bg-info' : 'bg-danger'"></div>

      <div [class.d-none]="!active"></div> <!--this is better bec i only control applying or not applying this class only not all classes--!>
      ```

      ```typescript
      active:boolean=true;
      ```

    - **Event binding**: we write `(click)="SayHelloInConsole()"` next to the button attributes, and the function is defined in the `.ts` file. We must set the button type to `type="button"`        and not `submit`, because if it is a submit button, the page reloads after the function runs, and the reload clears what was printed in the console, even if the input it's type is number it will pass as string , reference to get element instead of getelement by id ...
      
      ```html
      <input type="number" #reff>
      <button type="button" (click)="SayHelloInConsole(ref.value)">Say Hello</button>

      <select class="form-select" aria-label="Default select example"  [(ngModel)]="selectedCatID" (change)="FilterProducts()" >
       <option  *ngFor="let c of categories" [value]="c.id" >{{c.name}}</option>
       </select>

      <!--(change) event it called the function everytime the value of select change 
      ```

      ```typescript
      SayHelloInConsole(ref: string) {
        console.log(parseint(ref));
        this.y=+ref +3;
        this.y=Number(ref) + 3;

      }
      ```
      Note: difference between Onchange() hook and (change) event binding that (change) for select , input but Onchange render every time the @Input changes

    - **`keyup`** is a keyboard event. We pass the event from the HTML to the `.ts` file. `e.target` refers to the HTML input, so `e.target.value` gives its value, and `e.key` gives the key         that was just pressed.

      ```html
      <input type="text" (keyup)="onKeyUp($event)" />
      ```

      ```typescript
      onKeyUp(e: KeyboardEvent) {
        console.log((e.target as HTMLInputElement).value);
        console.log(e.key);
      }
      ```

    ### Two-way binding

    - **`ngModel`** (HTML -> TS -> HTML): we use it on an input that we want to link to the `.ts` file. What we type in the input (HTML -> TS) is shown again in another `<p>` or `<h1>` (TS ->       HTML).
    - To use `ngModel`, we must import `FormsModule` in the component where we use it. Practice it in the about component.
    - another example (drop down list of categories (html)) choose -> change in ts -> appear in another html number of id of this category
    - ngmodel makes on any input select input , input text .. if the user choose option number 2 then the value of all the selcet will be 2 

      ```html
      <input type="text" [(ngModel)]="userName" />
      <p>{{ userName }}</p>
      ```

      ```typescript
      userName: string = '';
      ```
      Another example 
      1. Create a select dropdown using *ngFor to display categories:
      ```bash
       <select class="form-select form-select-lg">
       <option *ngFor="let cat of categories" [value]="cat.id">
      {{cat.name}}
      </option>
      </select>
      ```
2. Define a variable in the TS file:

```typescript
selectedCatId: number = 0;
```
3. Bind ngModel to the select:
```bash
<select [(ngModel)]="selectedCatId">
```
4. Display the selected category ID:
```bash
<h1>{{selectedCatId}}</h1>
```
___________________________________________________________________________________________________________________________________________ 
28. Relative paths depend on the location of the HTML file:

    - `app.component.html` is inside `src/app`, so `../` takes us up to `src`, and the `assets` folder is there. That's why the image showed up.
    - `images.component.html` is inside `src/app/images`, so `../` only takes us up to `src/app`, which has no `assets` folder. That's why the image didn't show up. We need `../../` to reach `src`.
    - `./../../` is the same as `../../`.

    ```html
    <img src="../../assets/logo.png" />
    ```

29. **`*ngFor`**: we write it on the element that we want to repeat. `friends` is an array of strings in the `.ts` file. We must import `CommonModule` (in standalone components, we import `NgFor` or `CommonModule`)
    ```html
    <p *ngFor="let f of family">{{ f }}</p>

       @for (item of items; track item; let i=$index) {
    <li>{{ item }}</li>
     }@empty{
     <!--if array is empty-->
    }
    ```

    ```typescript
    family: string[] = ['haneen', 'hadeel', 'ehab', 'heba' , 'mero'];
    ```

    ```typescript
    <div *ngFor="let item of items; let i = index">
    
    @for (item of items; track $index; let i = $index) {
     <div>{{ i }} - {{ item }}</div>
    }
    ```
   ## `track $index` in Angular `@for`
   `track $index` makes Angular identify each item by its position (not its value), so it re-renders only what changed. Use `track item.id` instead when items can be added, removed, or reordered.

  ## `track $index` vs `track item.id` in Angular `@for`

  - `track $index` works fine for **static arrays** (items never added, removed, or reordered).
  - If the array changes, indexes shift to different items, so Angular treats them as changed and updates the DOM instead of moving the existing elements.
  - `track item.id` (or any unique value) lets Angular know exactly which item was removed or moved, so the others stay untouched.

 **Example:** items `[A, B, C]`, remove `A`:
 - `track $index` → all 3 positions look changed.
 - `track item.id` → only `A` is removed. (in case the array is not static)
 - ngfor gives us some variables not only index (index,count, first=true in the first item of the loop , last, even, odd)

30. **`*ngIf`**: we write it on a tag that we want to appear only if the condition is true. If the condition is not true and we want something else to appear, we use `ng-template` (it doesn't appear unless we call its reference).

    ```html
    <p *ngIf="isLoggedIn; else loginBlock">Welcome back</p>

    <ng-template #loginBlock>
      <p>Please log in</p>
    </ng-template>

    
    @if (score >= 90) {
    <p>Excellent</p>
    } @else if (score >= 50) {
     <p>Pass</p>
    } @else {
     <p>Fail</p>
    }
 

    ```

31. **`ngSwitch`**: we don't have to use a `div`. We can use any HTML element (`span`, `section`, etc.), or `ng-container` if we don't want an extra element in the DOM.

    ```html
    <ng-container [ngSwitch]="role">
      <p *ngSwitchCase="'admin'">Admin</p>
      <p *ngSwitchCase="'user'">User</p>
      <p *ngSwitchDefault>Guest</p>
    </ng-container>


    @switch (status) {
    @case ('active') {
    <p>User is active</p>
    }
    @case ('banned') {
    <p>User is banned</p>
    }
    @default {
    <p>Unknown status</p>
    }
    }
    ```

    **Note**: if it's number then write
    
    ```html 
    <p *ngSwitchCase="3">The number is 3</p>
    ```

33. **Directives**:

    - **Structural**: `for` loop, `if` condition, `switch` case (done).
    - **Attribute**: `ngClass` , `ngStyle` and `ngModel`
    - **Component**: routing / using selector  of the component in html .

34. **`ngClass`** gives us the ability to apply more than one class and more than one condition. We write it as an object: each key is a class name (or more than one class), and the value is the condition. If the condition is true, the class is applied.

    ```html
    <div [ngClass]="{ 'bg-info': active, 'text-white': active, 'bg-danger': !active }"></div>
    ```

35. **`ngStyle`**: we write it as an object, where the key is the CSS property and the value is the condition result. Here we use a real color value, not a Bootstrap class. (remove or add css property according to a condition) 

    ```html
    <div [style.color]="active ? 'red' : 'blue'"></div>
    <!--directive-->
    <p [ngStyle]="{ 'color': isBlue ? 'blue' : '', 'font-size': big ? '24px' : '16px' }">Text</p> <!--ngstyle better bec it controls mre than css property like ngclass (more than class)-->
    ```

# 36. Custom Directive
## Steps
- Create a folder called `directives`.
- Generate the directive: `ng g directive nameOfDirective`
- To use it, put the selector on any tag (like a `div`) and import the directive in the component's `.ts` file.

```html
<div appHighlight>Hello</div>
```

## How it works

- When you put the directive on a tag, Angular creates an instance of the directive class (e.g. `HighlightDirective`).
- The tag the directive is on is passed automatically to the constructor as an `ElementRef`.
- `ElementRef` is a big object. The tag itself is inside it, and you reach it with `nativeElement`.
- Use `.style` to change the style of the tag.

```typescript
constructor(ele: ElementRef) {
  ele.nativeElement.style.background = 'red';
}
```

## Using the element in other methods

- Variables in the constructor are only visible inside the constructor.
- To use the element in other methods, write `private` before it, then use it with `this.ele`.

```typescript
constructor(private ele: ElementRef) {}
```

## Events (hover)

- Add two methods, `over()` and `out()`, to change the color when the mouse enters or leaves the tag.
- Put `@HostListener` above each method so it is called when the event happens.

```typescript
@HostListener('mouseover')
over() {
  this.ele.nativeElement.style.background = 'grey';
}

@HostListener('mouseout')
out() {
  this.ele.nativeElement.style.background = 'white';
}
```

## Passing a value to the directive

### 1. Pass it to a property

- Add a property in the directive class and put `@Input()` before it.

```typescript
@Input() externalColor: string = '';
```

```html
<div appHighlight externalColor="yellow"></div>
```

### 2. Pass it to the directive itself

- Use the directive selector as the input name.

```html
<div appHighlight="green"></div>
```

```typescript
@Input('appHighlight') defaultColor: string = 'green';
```

- Then use `this.defaultColor` as the color.

## Note

- When the directive is used, the constructor runs first.
- If you use `this.defaultColor` inside the constructor, the input value is not ready yet, so you get the initial value instead of the passed one.
- Solution: to put this.ele.style....=this.default in the Onchanges not in constructor to be ready (bec i pass the variables via inputs)
- the lifecycle hooks can implements in any class not in the component only (can be in the directive) 
  
26. If we replace the `<router-outlet>` with the hero component, the hero component will always be displayed, and clicking on a navbar link will not change it. So we must use the `<router-outlet>` to switch between the pages.

36. **Routing** defines a group of routes. Based on the link we click, Angular shows the matching component inside the `<router-outlet>`. The base URL is fixed, while the path beside it is dynamic.

    1. First, in `app.routes.ts`, we write the paths and the component that we want to show when we go to each path.

       ```typescript
       export const routes: Routes = [
         { path: 'about', component: AboutComponent },
         { path: 'images', component: ImagesComponent },
         { path: 'contacts', component: ContactsComponent },
       ];
       ```

    2. Second, in the navbar, we delete `href="#"` and replace it with `routerLink="the path that we wrote in app.routes.ts"`.

       ```html
       <a routerLink="/about">About</a>
       ```

    3. Third, we import `RouterLink` in `navbar.component.ts`, and `RouterOutlet` in `app.component.ts`.
    4. Fourth, we use `<router-outlet>` in `app.component.html`, to determine where the components will appear.

       ```html
       <app-navbar></app-navbar>
       <router-outlet></router-outlet>
       ```

    5. Fifth, we import in `app.component.ts` all the components that we will use (about, images, and all the components that will replace the router outlet).

    - If we want to add `routerLinkActive="bg-success"`, we have to add it to all the links (about, images, contacts).
    - Don't forget to import `RouterLinkActive`.

      ```html
      <a routerLink="/about" routerLinkActive="bg-success">About</a>
      ```

37. In `app.routes.ts`, we have to determine where to go when the path is empty (for example, go to the home page by default). We can do it in two ways:

    ```typescript
    { path: '', component: HomeComponent }
    ```

    or

    ```typescript
    { path: '', redirectTo: 'home', pathMatch: 'full' }
    ```

    `redirectTo` must be used with `pathMatch`, which is either `full` or `prefix`. `full` means the path must be exactly, not just start with it. For example, `contacts` only, and not `contacts/aloo`.

38. If the user writes a path that is not defined, we have to tell Angular which path to go to. The wildcard path `**` must be the last path, not the first one, otherwise nothing will work.

    ```typescript
    { path: '**', component: ImagesComponent }
    ```

39. If we move in the navbar from section to section and scroll down in section 1, then move to section 2, section 2 will appear at the same scroll position, and we will have to scroll up again. To fix this, we configure the router in `app.config.ts`:

    ```typescript
    export const appConfig: ApplicationConfig = {
      providers: [
        provideRouter(
          routes,
          withInMemoryScrolling({
            scrollPositionRestoration: 'enabled', // go to the top of the page, or to the same position when we click on back
            anchorScrolling: 'enabled', // move via id
          })
        ),
      ],
    };
    ```
    -Anchor scrolling makes Angular automatically scroll to an element by its id when the URL contains a #fragment.
    -scrollPositionRestoration: 'enabled'	Scrolls to the top on navigation, and restores the previous position when clicking Back
    -anchorScrolling: 'enabled'	Scrolls to the element whose id matches the #fragment in the URL
    html
      ```html
    <a routerLink="/home" fragment="contact">Contact us</a>
    <section id="contact">...</section>
    ```
    - Clicking the link navigates to /home#contact and scrolls to the section with id="contact".
      Without anchorScrolling: 'enabled', the URL changes but the page does not scroll.

41. The Bootstrap class `fixed-top` fixes the navbar at the top of the page, so it stays visible while we scroll.

    ```html
    <nav class="navbar navbar-expand-lg bg-body-tertiary fixed-top"></nav>
    ```

    Because a fixed navbar is removed from the normal page flow, it covers the top of the content. We usually add top padding or margin to the page content to compensate.

42. In `app.routes.ts`, we add a `title` to the route, so the title appears in the browser tab when we move to this component.

    ```typescript
    { path: 'about', component: AboutComponent, title: 'About' }
    ```

43. **Nested routes**: all the routes that are in `app.routes.ts` now are direct children of the app component, because we put the `<router-outlet>` in the app component. But what if we want to make children inside `contacts`? In this case the route will be `/parent/children

    ```typescript
    {
      path: 'contacts',
      component: ContactsComponent,
      children: [
        { path: 'whatsapp', component: WhatsappComponent },
        { path: 'mobile', component: MobileComponent },
      ],
    }
    ```

    The contacts component must have its own `<router-outlet>`, which is where the children appear.

    ```html
    <button routerLink="whatsapp">whatsapp</button>
    <button routerLink="/contacts/email">email</button>
    <router-outlet></router-outlet>
    ```

    The rule: a `routerLink` without a leading `/` starts from the location of the component where the link is written. So in the contacts component, we can write `whatsapp` only, and it
    becomes `/contacts/whatsapp`. If the link starts with `/`, it starts from the root.

    In `routerLink`:

    - A path that starts with `/` (for example `/contacts/mobile`) starts from the root of the application, right after the base URL (http://localhost:4200).
    - A path without a leading `/` (for example `mobile`) is added to the current path, starting from the component where the link is written.

44. To create a component inside a specific folder, use `ng g c contacts/mobile` (`contacts` is the folder name, and `mobile` is the component name).

    ```bash
    ng g c contacts/mobile
    ```
45. **Data transfer** (this includes data that comes from an API). There are two cases:

    - **Components with a relation** (parent to child, or child to parent).
      - From parent to child: we get the data from the API only once in the parent, and transfer it to the child, instead of getting the data from the API twice.
    - **Components with no relation**.
      - We use a **service**, which is a class that can be injected into any component of the application.

46. To create many components with one command, we can use a loop in PowerShell:

    ```powershell
    foreach ($n in "Parent","Child") { ng g c $n --skip-tests }
    ```

47. When we pass data from the parent to the child, we follow these steps:

    1. Define the variable that will receive the value from the parent, using `@Input()` in the child `.ts` file.

       ```typescript
       import { Component, Input } from '@angular/core';

       export class ChildComponent {
         @Input() ValueFromParent: string = '';
       }
       ```

    2. Pass it from the parent to the child. Instead of `<app-child></app-child>`, we write:

       ```html
       <app-child [ValueFromParent]="X"></app-child>
       ```

       `X` is a value in the parent `.ts` file (from an API or static).

    3. In the child HTML, display it using string interpolation.

       ```html
       <p>{{ ValueFromParent }}</p>
       ```

48. **From child to parent.** To send data from the child to the parent, we use `@Output()` with an `EventEmitter`.
    in event we have to have publisher(child) (define event and when to fire) , subscriber (listen to the event) (parent)
    from parent to child i have ngOnChanges execute everytime the input changes but i don't have func to execute everytime the @output changes 
    u can only pass from child to parent via @output decorator but if the child changes the parent can't see anything except the initial value 

    - In `child.ts`, we define a variable with the `@Output()` decorator beside it, and its type must be an event (`EventEmitter`). It sends the event from the child to the outside. `EventEmitter` is generic, so we write the type of the data it sends, and it should have an initial value (`new EventEmitter()`).

    
      ```typescript
      //defime the event in the child 
      import { Component, EventEmitter, Output } from '@angular/core';

      export class ChildComponent {
        @Output() ValueFromChildToParent: EventEmitter<string> = new EventEmitter();
      }
      ```

    - If we make a click event in the child HTML, and a function for it in the child `.ts`, the event comes from the child. Now we want to send this event from the child to the parent.

    Steps:

    1. In `child.ts`, we define the output event emitter, and a function that the child HTML calls to send the emitter's value to the parent.

       ```typescript
       //fire the event (every time for example the total price change ) 
       sendToParent() {
         this.ValueFromChildToParent.emit('Hello from child');
       }
       ```

    2. In the child HTML, a button with a click event calls the function that is in `child.ts`.

       ```html
       <button type="button" (click)="sendToParent()">Send</button>
       ```

    3. In the parent HTML, we listen to the event emitter variable.

       ```html
       <app-child (ValueFromChildToParent)="funcInParent($event)"></app-child>
       ```

    4. In `parent.ts`, we define the function. Its parameter is a `string` because we sent a string in the emitter. We can print it with `console.log`.

       ```typescript
       funcInParent(msg: string) {
         console.log(msg);
       }
       ```

    49. **Transfer data between components that have no relation to each other.** We use a **service**.

    - Generate the service, and skip the tests too:

      ```bash
      ng g s products --skip-tests
      ```

    - Inject the service in any component `.ts` file that will use it, using `inject()`. The old way is to inject it in the constructor.

      ```typescript
      import { Component, inject } from '@angular/core';
      import { ProductService } from '../services/product.service';

      export class ProductsComponent {
        private productService = inject(ProductService);
        items: string[] = this.productService.items;
      }
      ```

      ```typescript
      // the old way: inject it in the constructor
      constructor(private productService: ProductService) {}
      ```

    - `@Injectable({ providedIn: 'root' })` means this service has only one copy (one instance) all over the project.

      ```typescript
      @Injectable({
        providedIn: 'root'
      })
      export class ProductService {
        items: string[] = ['Phone', 'Laptop', 'Tablet'];
      }
      ```

    - If we want the service to be seen only in a specific module, we delete `providedIn: 'root'` (not mandatory this step)
      and in `providers` of that module (for example `app.module.ts`) we add the service.

      ```typescript
      @NgModule({
        providers: [ProductService]
      })
      ```

    - If we put the service in the `providers` of a component/module, this component gets its own copy of the service, which is different from the copy that the other components use.

      ```typescript
      @Component({
        selector: 'app-products',
        template: '...',
        providers: [ProductService]
      })
      ```

    50. **Getting data from an API** (for example, JSONPlaceholder, a fake JSON API website).

    - `HttpClient` is the service we use to deal with data that comes from an API.
    - An **Observable** does not work unless we call `subscribe` on it (it is lazy).
    - We can cancel an Observable, but we can't cancel a Promise.
    - An Observable is better than a Promise, especially in performance.
    - (this.x) must be used inside a method or a constructor, not directly in the class body.

    Steps (we work in `app.config.ts`, the service, and the component `.ts`):

    1. In `app.config.ts`, we add `provideHttpClient()` so that Angular can inject `HttpClient` and use it.

       ```typescript
       import { provideHttpClient } from '@angular/common/http';

       export const appConfig: ApplicationConfig = {
         providers: [provideRouter(routes), provideHttpClient()],
       };
       ```

    2. In the service, we inject `HttpClient`.

       ```typescript
       import { Injectable, inject } from '@angular/core';
       import { HttpClient } from '@angular/common/http';
       import { Observable } from 'rxjs';

       @Injectable({
         providedIn: 'root'
       })
       export class ProductService {
         private http = inject(HttpClient);
       }
       ```

    3. In the service, we write a `getPosts` function that returns an `Observable<any>` and calls `get('url')`. We use `any` because the data that comes from the URL is not only the data itself: it is an object that contains the data (and other information).

       ```typescript
       getPosts(): Observable<any> {
         return this.http.get<product[]>('https://jsonplaceholder.typicode.com/posts');
       }
       ```

    4. In the component `.ts`, we inject the service, then we call `getPosts()` and `subscribe` to it, inside the constructor or `ngOnInit`.

       ```typescript
       private productService = inject(ProductService);
       posts: product[] = [];

       ngOnInit() {
         this.productService.getPosts().subscribe({
           next: (data) => {
             this.posts = data;
           },
           error: (err) => {
             console.log(err);
           },
         });
       }
       ```

    5. `next` receives the data that comes back, and `error` receives the error. We must write `subscribe` with these handlers, whether the request succeeds or fails.
    6. We must store the returned data in an array of the same type.
    
       ```typescript
       posts: product[] = [];
       ```
____________________________________________________________________________________________________________________________________________________________________________________________

51. **Component life cycle.** Every component goes through three phases:

    - **Init**: the component is created and shown in the DOM (it is initialized).
    - **Changes**: the data in the component changes, which triggers re-rendering.
    - **Destroy**: the component is removed, for example when it is replaced by another component.

52. Each component has life cycle functions (hooks) that we can write in its `.ts` file:
    - `constructor`: for initial values and dependency injection
    - `ngOnInit`: runs only one when the angular initialized the component , use it to get the data from the api 
    - `ngOnChanges`: it will be called everytime the input changes
    - `ngOnDestroy`: we use it, for example, to unsubscribe from an API or to turn off a timer, so we don't waste the memory of the application.
    - `ngAfterviewInit`: we use it if we want to catch tag in the component after initiallizing the component 

53. We don't write logic in the `constructor`. We write it in `ngOnInit`, for example:

    ```typescript
    ngOnInit() {
      this.productService.getPosts().subscribe((data) => {
        this.posts = data;
      });
    }
    ```

54. **NgOnInit and NgOnChanged**:

    1. **`ngOnInit`**: we write `implements OnInit`, then we write `ngOnInit()` in the `.ts` file.

       ```typescript
       import { Component, OnInit } from '@angular/core';

       export class LifeCycleComponent implements OnInit {
         ngOnInit() {
           console.log('component initialized');
         }
       }
       ```

    2. **`ngOnChanges`**: if there is a change in an `@Input()` of this component, Angular executes this function every time the value of the input changes,
       and the UI is re-rendered for the component. When we `console.log(changes)`, we see the current value, is the first change or not, and the previous value.

       ```typescript
       import { Component, Input, OnChanges, SimpleChanges } from '@angular/core';

       export class ChildComponent implements OnChanges {
         @Input() ValueFromParent: string = '';

         ngOnChanges(changes: SimpleChanges) {
           console.log(changes);
         }
       }
       ```

    4. **`ngOnDestroy`**: it runs when the component is removed (see the `lifecycle-hooks` component).

   ```typescript
    export class LifeHookCycleComponent implements OnInit , OnDestroy{

  ngOnDestroy(): void {
    this.cancelRequest.unsubscribe();
    console.log("fuck");
  }

  arr:Userpost[] =[];

  cancelRequest!: Subscription //means that this variable will define to it value before using it so no need to worry 
  
  private readonly ProductService = inject(ProductService);

  ngOnInit(): void {
   this.getAllposts();
   
}

getAllposts()
{
 this.cancelRequest=this.ProductService.getProducts().subscribe({
      next: (data) => this.arr = data,
      error: (error) => console.log(error),
      complete: () => console.log("Finished")
    })
}
 ```

55. `getProducts` returns an Observable, and an Observable has no `unsubscribe` function by itself.
     We must first `subscribe`, then store the subscription in a variable of data type subscription, and then unsubscribe from it in `ngOnDestroy`.

    To check that the unsubscribe works:

    1. Open the browser's DevTools (Inspect), then go to the **Network** tab.
    2. In the throttling list, choose **GPRS** or **2G** (slow network).
    3. Check **Disable cache**.
    4. Move from this component to another component while the request is still loading. The request should be cancelled.

57. **Disable cache**: the cache is a place where the browser saves a copy of files and requests (images, JSON, JS, ...) after the first load, so the next time it gets them from the device instead of requesting them from the server again, which makes the page faster. We disable it while testing, so every request goes to the server again.

58. `ngOnChanges` runs before `ngOnInit`, not the opposite, because the component will not appear in the DOM unless all its inputs are ready. The child component waits for its inputs, because its logic is based on them, so `ngOnChanges`.

59. The `constructor` runs before all the life cycle hooks. `ngOnInit` means that Angular takes an instance of the component and puts it in the DOM, and taking an instance means that the `constructor` must execute first. So Angular must create the instance of the component (which executes the `constructor`) before it calls any life cycle hook.

_________________________________________________________________________________________________________________________________________________________________________________________

59. **Reactive forms.** To use them, we must import `ReactiveFormsModule` in the component (or module).

    Steps:

    1. In the `.ts` file, we create a variable of type `FormGroup`, and each input inside it is a `new FormControl(initialValue, validators)`.

       ```typescript
       import { Component } from '@angular/core';
       import { FormControl, FormGroup, ReactiveFormsModule, Validators } from '@angular/forms';

       export class LoginComponent {
         LoginForm: FormGroup = new FormGroup({
           email: new FormControl(null, [Validators.required, Validators.email]),
           password: new FormControl(null, [Validators.required, Validators.minLength(3)]),
         });

         SubmitTheForm(form: FormGroup) {
           console.log(form);
         }
       }
       ```

    2. In the HTML, we add `[formGroup]` to the `<form>` with the name of the form that is in the `.ts` file, and `(ngSubmit)` with the function in the `.ts` file.
    3. Beside each input, we must write `formControlName` with the name of the control.

       ```html
       <form [formGroup]="LoginForm" (ngSubmit)="SubmitTheForm(LoginForm)">
         <input type="email" class="form-control" formControlName="email" />
         <input type="password" class="form-control" formControlName="password" />
         <button type="submit">Login</button>
       </form>
       ```

    - `[formGroup]` helps Angular know the `formControlName`s, and it collects them together, so we can use `form.value`, `form.valid`, and `form.reset()`.
    - `FormControl` takes the initial value and the validators, such as `Validators.required` and `Validators.minLength(3)`.

60. To check if the form is valid or not, we send the whole `form` (not `form.value`), so we can see the status. In DevTools, open the console, then `controls` -> `password` -> `errors` and `status` (`VALID` or `INVALID`).

61. To show the errors under each input, we check the control's `errors`. Here we also check `touched`, because the errors must appear only after the user touches the input (focuses on it and leaves it), not once the page opens.

    ```html
    <div class="alert alert-danger" *ngIf="LoginForm.get('email')?.errors && LoginForm.get('email')?.touched">
      <p *ngIf="LoginForm.get('email')?.errors?.['required']">Email is required</p>
      <p *ngIf="LoginForm.get('email')?.errors?.['email']">Invalid email format</p>
    </div>
    ```

62. **Show password** We define a boolean variable and a function that toggles it:

    ```typescript
    showPassword: boolean = false;

    displayPassword() {
      this.showPassword = !this.showPassword;
    }
    ```

    In the HTML, we bind the input `type` to this variable, and the button must be `type="button"` so it doesn't submit the form.

    ```html
    <input [type]="showPassword ? 'text' : 'password'" class="form-control" formControlName="password" />
    <button type="button" (click)="displayPassword()">Show</button>
    ```

    63. To receive JSON data, we have to create an `interface` that describes its shape. There is a website that converts JSON to a TypeScript interface easily: [transform.tools/json-to-typescript](https://transform.tools/json-to-typescript)

    ```typescript
    export interface Post {
      userId: number;
      id: number;
      title: string;
      body: string;
    }
    ```

    Then we use the interface instead of `any`:

   ```bash
   ng g i NameOfInterface

   ```

   ```typescript
    getPosts(): Observable<Post[]> {
      return this.http.get<Post[]>('https://jsonplaceholder.typicode.com/posts');
    }
   ```

64. In the `next` callback, we check the length of the data first before using it.

    ```typescript
    next: (data) => {
      if (data.length > 0) {
        this.posts = data;
      }
    }
    ```

65. To filter the data according to what we write in the search input, we use a **pipe** A pipe is a class with the logic written in its `.ts` file. There are two kinds: built-in pipes and custom pipes.(pipe on values (properties) but directives on tags) 

    Built-in pipes, for example:

    ```html
    <p>{{ name | uppercase }}</p>
    <p>{{ price | currency : 'EGP' }}</p>
    ```

66. **Custom pipe.** We generate it with the CLI (we can put it in a `pipes` folder): (pipe if i want to make method but globally in the project not in certain component)

    ```bash
    ng g pipe pipes/searchPipe --skip-tests 
    ```

    - `@Pipe` is the decorator, and `name` is the name that we use to call the pipe in the HTML.
    - `transform` is the function where we write the logic. It receives the value that we write in the search bar and the whole array to compare with. It returns only the products that match.
    - A pipe takes its first parameter from the left side of | (the value being transformed). Every additional parameter is passed after a : (colon), with each parameter getting its own colon.

    ```typescript
    import { Pipe, PipeTransform } from '@angular/core';
    import { ProductInterface } from '../product-interface';

    @Pipe({
      name: 'searchPipe',
      standalone: true
    })
    export class SearchPipePipe implements PipeTransform {
      transform(products: ProductInterface[], value: string): ProductInterface[] {
        return products.filter(p => p.name.toLowerCase().includes(value.toLowerCase()));
      }
    }


    transform(value: number, power:number=2): number {
    return Math.pow(value,power)
    }
    ```

67. **Using the pipe**:

    - We make an input with `ngModel` on a property (`searchTerm`).
    - In the card that we loop on, we add the pipe after the array, and pass the search value after `:`.
    - If we want to pass another parameter, we add another parameter in `transform`, and pass it with another `:` (right now it takes two things only: the array and the search value).
    - Don't forget to import the pipe (`SearchPipePipe`) and `FormsModule` in `home.component.ts`.
    - The pipe transform execute every time one of it's arguments change 
   
    ```html
    <input type="text" placeholder="search by name...." [(ngModel)]="searchTerm" />

    <div class="card" *ngFor="let p of Products | searchPipe : searchTerm">
      <h4 class="card-title">{{ p.id }} {{ p.name }}</h4>
    </div>
    ```

    ```typescript
    searchTerm: string = '';

    @Component({
      imports: [CommonModule, FormsModule, SearchPipePipe],
    })
    ```
    ____________________________________________________________________________________________________
    69. **Navigate to product details.** When we click on a product card, we go to a product details component that shows the data of this product, using its `id`. For example, the API link is `https://api.mydummyapi.com/categories/products/1`.

    Steps:

    1. Create the component:

       ```bash
       ng g c productDetails --skip-tests
       ```

    2. In `app.routes.ts`, create a route with a dynamic `:id` parameter:

       ```typescript
       { path: 'productDetails/:id', component: ProductDetailsComponent, title: 'Product Details' }
       ```

    3. In the product service, add a function that takes the `id` and gets the product. We use backticks to be able to use `${}`.

       ```typescript
       getProductDetailsByID(id: number) {
         return this.http.get<ProductInterface>(`https://api.mydummyapi.com/categories/products/${id}`);
       }
       ```

    4. In `home.component.html`, add `routerLink` on the card, with binding, and pass the `id` (we must import `RouterLink` in `home.component.ts`):

       ```html
       <div class="card" *ngFor="let p of Products | searchPipe : searchTerm" [routerLink]="['/productDetails', p.id]">
         <h4 class="card-title">{{ p.id }} {{ p.name }}</h4>
       </div>
       ```

       Another way is to put a click event on the card that calls a function in the `.ts` file, which navigates to the new component.

    5. In `product-details.component.ts`, inject `ActivatedRoute` to take the `id` from the URL. `ActivatedRoute` takes a snapshot of the current URL, so we can read what we need from it. Then, in `ngOnInit`, we get the data from the service and store it in a variable.

       ```typescript
       export class ProductDetailsComponent implements OnInit {
         product?: ProductInterface;
         private readonly productService = inject(ProductService);
         private readonly activatedRoute = inject(ActivatedRoute);

         ngOnInit(): void {
           const id = this.activatedRoute.snapshot.params['id'];
           this.productService.getProductDetailsByID(id).subscribe({
             next: (data) => (this.product = data),
             error: (error) => console.log(error),
           });
         }
       }
       ```

    6. In the HTML, we show the data. If the image doesn't exist, we show a placeholder image instead:

       ```html
       <div class="col-md-3">
         <img [src]="product?.image ?? './assets/images/no-image.svg'" class="w-100" alt="" />
       </div>
       ```

70. In the product details component, we can't check `data.length > 0`, because the API returns one object, not an array.

(71). Before deploying the project to hosting, change all image paths so they start with `./` followed by the `assets` folder.

    - `/` means start from the **root of the domain**.
    - `./` means start from the **current location**.
    - On hosting, the project is sometimes placed in a **sub-folder** (for example `domain.com/myapp/`). A path starting with `/` ignores that sub-folder, so the browser looks in the wrong place and the image appears broken.

  ```bash
    `/assets/images/logo.png` -> `domain.com/assets/images/logo.png` -> Not found (broken image) 
    `./assets/images/logo.png` -> `domain.com/myapp/assets/images/logo.png` -> Found 
  ```
   ```html
    <!-- before: may break on hosting -->
    <img src="/assets/images/logo.png" />

    <!-- after: works on hosting -->
    <img src="./assets/images/logo.png" />
   ```

-So always change `/assets/...` to `./assets/...` before deploying.
his change is only for images inside our project. Images that come from an API as a full link (such as `product.image`) don't need to be changed.
```bash
?. vs ??
?. (Optional Chaining) = “don’t throw an error”
?? (Nullish Coalescing) = “if empty, use the fallback”
|| vs ??
|| treats any falsy value as empty: null, undefined, '', 0, false
?? treats only null and undefined as empty
```
___________________________________________________________________________________________________________________________________________________________________
71. **Interceptor.** An interceptor is a layer between the request and the response. Every request that goes from the browser to the server passes through it, and so does the response that comes back. We use it for logic that applies to **every** request or response, for example:

    - Showing a loader when a request starts, and hiding it when the response arrives.
    - Adding the user's token to every request.

    Without an interceptor, we would have to write `show` and `hide` inside every component (before and after calling the service). With an interceptor, we write it once.

    **Loader example (steps).**

    1. Create the loader component and the loader service. We need a service because `show` and `hide` work at the level of the whole application, and anything that is shared between components goes in a service.

       ```bash
       ng g c loader --skip-tests
       ng g s loader --skip-tests
       ```

    2. In the loader service, create a property `isLoading` of type `BehaviorSubject<boolean>` with an initial value `false`. We use a `BehaviorSubject` because it is a property that holds a value and emits changes (it is not a function, and it is not data coming from an API to use observable). Then add two functions, `show` and `hide`, that change the value using `.next()`.

       ```typescript
       import { Injectable } from '@angular/core';
       import { BehaviorSubject } from 'rxjs';

       @Injectable({
         providedIn: 'root'
       })
       export class LoaderService {
         isLoading: BehaviorSubject<boolean> = new BehaviorSubject<boolean>(false);

         show() {
           this.isLoading.next(true);
         }

         hide() {
           this.isLoading.next(false);
         }
       }
       ```

    3. In `loader.component.ts`, create a boolean property `showLoader`, inject the loader service, and subscribe to `isLoading` to update `showLoader`.

       ```typescript
       import { Component, inject } from '@angular/core';
       import { LoaderService } from '../loader.service';

       export class LoaderComponent {
         private readonly loaderService = inject(LoaderService);
         showLoader: boolean = false;

         constructor() {
           this.loaderService.isLoading.subscribe((value) => (this.showLoader = value));
         }
       }
       ```

    4. In `loader.component.html`, show the loader only if `showLoader` is `true`.

       ```html
       <h1 class="h1 text-success position-absolute top-5 start-50" *ngIf="showLoader">
         Loading....
       </h1>
       ```

    5. Create the interceptor. For every request, `show` runs, and when the response arrives, `hide` runs (`finalize` runs when the request finishes, whether it succeeded or failed).

       ```bash
       ng g interceptor loader --skip-tests
       ```

       ```typescript
       import { HttpInterceptorFn } from '@angular/common/http';
       import { inject } from '@angular/core';
       import { finalize } from 'rxjs';
       import { LoaderService } from './loader.service';

       export const loaderInterceptor: HttpInterceptorFn = (req, next) => {
         const loader = inject(LoaderService);
         loader.show();
         return next(req).pipe(finalize(() => loader.hide()));
       };
       ```

    6. Register the interceptor in the application providers (in `app.config.ts`).

       ```typescript
       import { provideHttpClient, withInterceptors } from '@angular/common/http';

       export const appConfig: ApplicationConfig = {
         providers: [
           provideRouter(routes),
           provideHttpClient(withInterceptors([loaderInterceptor])),
         ],
       };
       ```

       If the project uses the class-based interceptor (modules), register it like this. `multi: true` means this interceptor does not replace the others: Angular keeps all of them and runs them one after another, so we can have more than one interceptor.

       ```typescript
       providers: [
         {
           provide: HTTP_INTERCEPTORS,
           useClass: LoaderInterceptor,
           multi: true,
         },
       ]
       ```

    7. Import the loader component and use it by its selector in every component where we want the loader to appear. The parent container should have `position-relative` so the loader is positioned correctly.

       ```html
       <div class="container pb-5 position-relative">
         <app-loader></app-loader>
         <div class="row">...</div>
       </div>
       ```
       or call it in app.component.html (the first selector) 

______________________________________________________________________________________________

71. **Guard.** A guard works like a security guard (a bodyguard) for our routes. If the user is not authenticated, he can't go to any page except the login page. After he is authenticated, he can go to all pages.

    - A guard is a TypeScript file that contains a function. In this function, we write a condition: if it returns `true`, the user is allowed to pass to the route.
    - We add the guard only to the paths in `app.routes.ts` that we want the user to be authenticated to reach.
    - Generate it with the CLI:

      ```bash
      ng g guard auth --skip-tests
      ```

72. **The guard condition.** In a real project, the condition checks if the user exists in our database. Here we don't have a database, so we save the `authorized` value in the `localStorage` when the user submits the login form (this is only an example).

    ```typescript
    submitLoginForm(form: FormGroup) {
      localStorage.setItem('authorized', 'true');
      console.log(form);
    }
    ```

    ```typescript
    import { CanActivateFn } from '@angular/router';

    export const authGuard: CanActivateFn = (route, state) => {
      const auth = localStorage.getItem('authorized');
      if (auth == 'true') {
        return true;
      }
      return false;
    };
    ```

73. **Adding the guard to the route.** In `app.routes.ts`, we add `canActivate` to the path. It is an array because we can have more than one guard on the same route.

    ```typescript
    {
      path: 'productDetails/:prodId',
      canActivate: [authGuard],
      component: ProductDetailsComponent,
      title: 'productDetails',
    }
    ```

74. **Redirect to login (programmatic navigation).** If the condition is false, just returning `false` keeps the user where he is (no matter how many times he clicks on home, nothing happens). We want to tell Angular: if the condition is false, navigate to the login component. For that we use **programmatic navigation**, which means navigating automatically from the code, without the user clicking on a link.

    ```typescript
    import { inject } from '@angular/core';
    import { CanActivateFn, Router } from '@angular/router';

    export const authGuard: CanActivateFn = (route, state) => {
      const auth = localStorage.getItem('authorized');
      const router = inject(Router);

      if (auth == 'true') {
        return true;
      } else {
        router.navigate(['/login']); //without it it will stay in the same page u r in
        return false;
      }
    };
    ```

    So if `authorized` is `'true'`, the user goes to the page, otherwise he goes to the login page.

75. **More than one guard on the same route:** all of them must return `true`, otherwise the user can't enter the route.
____________________________________________________________________________________________________________________________
76. **`ng-content`, `ng-container`, and `ng-template`.**

    - **`ng-template`**: we give it a reference (`#name`), and it is not rendered in the DOM unless we call it through its reference (or a condition that uses it is true). It works with structural directives like `ngFor`, `ngIf`, and `ngSwitch`.

      ```html
      <p *ngIf="isLoggedIn; else loginBlock">Welcome back</p>

      <ng-template #loginBlock>
        <p>Please log in</p>
      </ng-template>
      ```
      ### Calling `ng-template` Without a Condition


      Use `ngTemplateOutlet`:

      ```html
       <ng-template #myTemplate>
       <h1>Hello</h1>
       </ng-template>

       <ng-container [ngTemplateOutlet]="myTemplate"></ng-container>

      ```

    **Difference:**
   - `*ngIf`: Displays a template based on a condition.
   - `ngTemplateOutlet`: Displays a template using its reference directly, without requiring a condition.

- **`ng-container`**: we can't have two structural directives on the same element. So instead of adding a useless `div` to the DOM, we use `ng-container`, which groups the elements without adding anything to the DOM.

  ```html
         <ng-container *ngIf="products.length > 0">
        <div *ngFor="let p of products">{{ p.name }}</div>
      </ng-container>
  ```

    - **`ng-content`**: we know that we can pass data from the parent to the child through `@Input()` properties. But what if we want to send **HTML content** to the child? We write the content between the child tags in the parent, and the child shows it in the place of `<ng-content>`.

      Child HTML:

      ```html
      <div class="bg-danger text-white">
        <ng-content></ng-content>
      </div>
      ```

      Parent HTML:

      ```html
      <app-child>
        <p>hello from parent</p>
        <h1>second element</h1>
        <h1>third element</h1>
      </app-child>
      ```

77. **Selecting specific content with `select`.** If we want to show only specific elements from the projected content, we use the `select` attribute on `ng-content`. Here we select the element that has the attribute `first`.

    Child HTML:

    ```html
    <div class="bg-danger text-white">
      <ng-content select="[first]"></ng-content>
    </div>
    ```

    Parent HTML:

    ```html
    <app-child>
      <p first>hello from parent</p>
      <h1>second element</h1>
      <h1>third element</h1>
    </app-child>
    ```
    _________________________________________________________________________________________________________________________________________________________________________________
78. As we know, a SPA moves between pages without refreshing. But this makes the first request take a long time, because all the files (CSS, HTML, JS) of all the pages are downloaded with the first request. So we use **lazy loading**: Angular splits the application into separate chunks, and downloads a page's files only when the user navigates to it.

79. For example, the login and register components are not needed while the user is on the home page, so they are good candidates for lazy loading.

80. **Lazy loading with standalone components (Angular 17+).** We use `loadComponent` for a single component, and `loadChildren` for a group of routes.

    ```typescript
    // app.routes.ts
    //./ current folder , /login (folder name) , /login.component the component 
    //it return promise so i use after it then to load the component 
    export const routes: Routes = [
      { path: 'home', component: HomeComponent, title: 'Home' },
      {
        path: 'x',
        loadComponent: () =>
          import('./x/x.component').then((m) => m.xComponent),
        title: 'x',
      },
      {
        path: 'auth',
        loadChildren: () => import('./auth/auth.routes').then((m) => m.AUTH_ROUTES),
      },
    ];
    ```
    --instead of using import { AUTH_ROUTES } from './auth/auth.routes'; in normal loading so we use import().then in lazy loading
    --in component and module too (module ./auth/auth.routes) will load all component which are in this module route (pathes)
    --if inside auth.routes you use loadComponent for each page, each page will load on its own instead of all of them loading together.

    ```typescript
    // auth/auth.routes.ts
    import { Routes } from '@angular/router';

    export const AUTH_ROUTES: Routes = [
      {
        path: 'login',
        loadComponent: () =>
          import('./login/login.component').then((m) => m.LoginComponent),
        title: 'login',
      },
      {
        path: 'register',
        loadComponent: () =>
          import('./register/register.component').then((m) => m.RegisterComponent),
        title: 'register',
      },
    ];
    ```

    The URLs become `/auth/login` and `/auth/register`.

82. **Lazy loading with modules.** We create a module with its own routing module, then load it with `loadChildren` in the main routes. (OLD_WAY_NOT_RECOMMENDED)

    ```bash
    ng g module auth --routing
    ```

   1. `auth-routing.module.ts`: contains the routes of the Auth feature. We use `forChild` (not `forRoot`).

       ```typescript
       const routes: Routes = [
         { path: 'login', component: LoginComponent },
         { path: 'register', component: RegisterComponent },
       ];

       @NgModule({
         imports: [RouterModule.forChild(routes)],
         exports: [RouterModule],
       })
       export class AuthRoutingModule {}
       ```

   2. `auth.module.ts`: declares the components and imports the routing module.

       ```typescript
       @NgModule({
         declarations: [LoginComponent, RegisterComponent],
         imports: [CommonModule, AuthRoutingModule],
       })
       export class AuthModule {}
       ```

   3. `app-routing.module.ts`: lazy loads the Auth module with `loadChildren`.

       ```typescript
       const routes: Routes = [
         {
           path: 'auth',
           loadChildren: () =>
             import('./auth/auth.module').then((m) => m.AuthModule),
         },
       ];
       ```

   The difference between the files:

   - `auth-routing.module.ts`: has the routes.
   - `auth.module.ts`: has the components and the routing module.
   - `app-routing.module.ts`: loads the Auth module using `loadChildren`.

**Note:** in NgModules, the components must be non-standalone (`standalone: false`) so they can be placed in `declarations`. Also, `AuthModule` must not be imported in `AppModule`, otherwise it loads eagerly and the lazy loading is useless.
__________________________________________________________________________________________________________
*Notes in e-commerce*
1. we will have two layouts(components) (auth layout: sign in , sign up) and (blank layout: home , products and so on)
   each one of them will have children 
2. Auth route in app route if path auth then load all the component which is in auth module and if in auth module there are lazy components so they will load if there is a path called like login
(or if u will not have for each one route file so in load component the import wil be the blank/auth component)

**RECOMENDED + auth orutes file from first way no need to generate module **
```typescript
 // app.routes.ts
export const routes: Routes = [
  {
    path: 'auth',
    loadComponent: () => import('./layouts/auth-layout/auth-layout.component')
      .then(m => m.AuthLayoutComponent),
    loadChildren: () => import('./auth/auth.routes')
      .then(m => m.AUTH_ROUTES),
  },
  {
    path: '',
    loadComponent: () => import('./layouts/blank-layout/blank-layout.component')
      .then(m => m.BlankLayoutComponent),
    children: [
      { path: 'home', loadComponent: () => import('./home/home.component').then(m => m.HomeComponent) },
      { path: 'products', loadComponent: () => import('./products/products.component').then(m => m.ProductsComponent) },
    ],
  },
];
```
3. the routeroutlet will be in the app.component between the blank and auth and we will have another router outlet for the children but inside the blank/auth component
4. Empty child path in Angular routes
   A child route with `path: ''` matches when the URL reaches the parent route with nothing after it. This lets you show a default page inside the parent's `<router-outlet>`.
5. bootstrap and font awesome we have to write them in angular.json in scrpts and styles
6. **Custom validator (confirm password).** Built-in validators like `required` and `email` check one control only. When we need to compare two controls (password and confirm password),
    we write a custom validator on the **whole form group**.

    Steps:

    1. Create the form with its controls. `confirmPassword` has no validators on itself, because the validator will be on the group.

       ```typescript
       registerForm: FormGroup = new FormGroup(
         {
           email: new FormControl('', [Validators.required, Validators.email]),
           password: new FormControl('', [
             Validators.required,
             Validators.pattern(/^[a-zA-Z0-9_@]{6,}$/),
           ]),
           confirmPassword: new FormControl(),
           phoneNumber: new FormControl('', [
             Validators.required,
             Validators.pattern(/^01[0125][0-9]{8}$/),
           ]),
         },
         { validators: [this.validateConfirmPassword] } as FormControlOptions
       );
       ```

       The second argument of `FormGroup` is an options object, where `validators` is the array of validators that run on the whole group. `as FormControlOptions` is only a TypeScript cast to avoid a type error.

    2. Write the validator function. It receives the whole form, gets the two controls with `form.get(...)`, compares them, and sets the error on `confirmPassword` using `setErrors`.

       ```typescript
       validateConfirmPassword(form: FormGroup): void {
         const password = form.get('password');
         const confirmPassword = form.get('confirmPassword');

         if (confirmPassword?.value === '') {
           confirmPassword.setErrors({ required: true });
         } else if (password?.value !== confirmPassword?.value) {
           confirmPassword?.setErrors({ mismatch: true });
         }
       }
       ```

       - If the confirm field is empty, the error is `required`.
       - If the two values are different, the error is `mismatch` (a name we choose ourselves).
       - If they match, no error is set, so the control is valid.

    3. Show the error under the input, using the error name that we chose.

       ```html
       <div class="alert alert-danger"
            *ngIf="registerForm.get('confirmPassword')?.errors && registerForm.get('confirmPassword')?.touched">
         <p *ngIf="registerForm.get('confirmPassword')?.errors?.['required']">Confirm password is required</p>
         <p *ngIf="registerForm.get('confirmPassword')?.errors?.['mismatch']">Passwords do not match</p>
       </div>
       ```
   7. To disable the submit button while the form is invalid, we bind the `disabled` property to the form status. The button is enabled only when all the validators pass.
   8. **Local Storage vs. Session Storage**

    - **Local Storage:** the data stays saved even after we close the browser or restart the device. It is deleted only when the user deletes it or the code removes it.
    - **Session Storage:** the data stays saved as long as the tab is open. When we close the tab, the data is deleted.

    Examples:

    - **Local Storage:** saving the user's preferred language.
    - **Session Storage:** saving temporary data while the user is using the page.

    ```typescript
    // Local Storage
    localStorage.setItem('lang', 'ar');
    const lang = localStorage.getItem('lang');
    localStorage.removeItem('lang');

    // Session Storage
    sessionStorage.setItem('step', '2');
    const step = sessionStorage.getItem('step');
    sessionStorage.removeItem('step');
    ```

    ```html
    <button class="main-btn" type="submit" [disabled]="signupForm.invalid">Register</button>
    ```
  9. to reach the local storage -> inspect -> Application -> local/session storage
  10. **Why do we use `JSON.stringify()` with Local Storage?**

    Local Storage can store **strings only**, not objects or arrays directly. So before saving, we convert the data to a string with `JSON.stringify()`. When we need it back as an array or object, we use `JSON.parse()`.

    Here is the example from the auth service:

  ```typescript
    register(signUpForm: User) {
      const usersArray = localStorage.getItem('usersArray');

      if (!usersArray) {
        localStorage.setItem('usersArray', JSON.stringify([signUpForm]));
      }
    }
  ```

  - `localStorage.getItem('usersArray')` returns a string, or `null` if nothing is saved yet.
  - `[signUpForm]` creates an array that contains the first user.
  - `JSON.stringify([signUpForm])` converts this array to a string, so we can save it.

    Without `JSON.stringify()`, the data is not saved correctly:

    ```typescript
    // wrong: the object is converted to "[object Object]" and the data is lost
    localStorage.setItem('usersArray', signUpForm);

    // correct: the object is converted to a valid string
    localStorage.setItem('usersArray', JSON.stringify([signUpForm]));

    //[] creates array of strings the first item is the signUpForm
    ```

    To get the data back as an array (or object), we use the opposite:

    ```typescript
    const users = JSON.parse(localStorage.getItem('usersArray')!);
    ```
11. after sign the form reset it bec when i check the form is valid or not it will return false so it prevent saving the same form twice

    Summary:

    - `JSON.stringify()`: object or array to string (for saving).
    - `JSON.parse()`: string to object or array (for using).
    - you allow to use push after JSON.parse (to be normal array) then convert it to array of strings again

  12. **Destructuring.** Destructuring means taking a property out of an object and putting it in a variable with the same name.

  ```typescript
    const { email } = signUpForm;
  ```

  This means: "take the `email` property from the `signUpForm` object and put it in a variable named `email`". It is the same as writing:

  ```typescript
    const email = signUpForm.email;
  ```

    We can also take more than one property at once:

  ```typescript
    const { email, password } = signUpForm;
  ```

  **Important:** the variable name must match the property name in the object (`email`).

  13. **Login function (auth service).**

  ```typescript
    login(signUpForm: User): Boolean {
      const usersArray = localStorage.getItem('usersArray');
      if (usersArray) {
        const array = JSON.parse(usersArray);
        const { email } = signUpForm;
        const checkUser = array.find((user: User) => user.email === email);
        if (checkUser) {
          return true;
        }
      }
      return false;
    }
  ```
*Note* if login is false then router.navigate()

14. there is an angular package called ngx-toaster (in npm there is a documentation how to use it)
15. we will simulate the token so when the user logged in in loin we will add in the local storage value and when he signout we will delete it 
    after that we will put guard in the home , ... and other pages to check if the user logged in or not 
16. add the guard in the blank component (so it's like u added it o it and their children too) 

