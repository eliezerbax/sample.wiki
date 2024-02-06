Error: src/app/app.component.ts:6:12 - error NG2010: 'imports' is only valid on a component that is standalone.

6   imports: [RouterOutlet],
             ~~~~~~~~~~~~~~

  src/app/app.component.ts:10:14
    10 export class AppComponent {
                    ~~~~~~~~~~~~
    Did you forget to add 'standalone: true' to this @Component?