<img src="docs/ng-dga-logo.svg" alt="ng-dga" width="220" />

**English** | [العربية](README.md)

# ng-dga

Ready-made Angular components for Saudi government websites, based on the DGA Platforms Code. Made by the King Salman Global Academy for Arabic Language, with Arabic and right-to-left as the defaults.

**[Browse the documentation and components](https://ksaa-nlp.github.io/ng-dga/)** · [npm package](https://www.npmjs.com/package/@ksaa-nlp/ng-dga) · [User guide (PDF)](https://ksaa-nlp.github.io/ng-dga/user-guide.pdf) · [Updates](https://ksaa-nlp.github.io/ng-dga/?path=/docs/ng-dga-updates--docs)

The documentation site and the user guide are in Arabic.

[![Home page of the documentation site](assets/home.png)](https://ksaa-nlp.github.io/ng-dga/)

## Features

- **Based on the Platforms Code:** colors, spacing and fonts come from its design tokens.
- **Arabic first:** right-to-left layout and an Arabic font are included. English is supported too.
- **Accessible:** works with the keyboard and screen readers, and is checked with axe.
- **Desktop and mobile:** adapts to the width of the screen.
- **Ready for AI agents:** the package includes instructions and a reference for every component.

## Install

You need an Angular 22 application. Tailwind is not required.

```bash
npx ng add @ksaa-nlp/ng-dga
```

The command adds the stylesheet and the Arabic font, and sets the language and direction of the page.

## Your first component

```ts
import { Component } from '@angular/core';
import { KsaaButtonComponent } from '@ksaa-nlp/ng-dga';

@Component({
  selector: 'app-root',
  imports: [KsaaButtonComponent],
  template: `<ksaa-button label="حفظ" (clicked)="save()" />`,
})
export class App {
  protected save(): void {
    console.log('Saved');
  }
}
```

For an English page, set `locale="en"` on the components that have `locale`, and `dir="ltr"` on those that have `dir`. The full steps are in the [get started guide](https://ksaa-nlp.github.io/ng-dga/?path=/docs/ng-dga-get-started--docs) (Arabic).

## Ready prompts for AI agents

- **An existing project:** a prompt that checks how well it fits the library without changing it, then writes a report and a plan.
- **A new project:** enter its name, description and pages, and copy a prompt that builds it with Angular and the library.

**[Open the prompts page](https://ksaa-nlp.github.io/ng-dga/?path=/docs/ng-dga-prompts--docs)** (Arabic)

## Components

| Group | Components |
| --- | --- |
| **Buttons and links** | [Button](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-button--docs), [Link](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-link--docs) |
| **Forms** | [Text input](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-textinput--docs), [Textarea](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-textarea--docs), [Number input](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-number-input--docs), [Date input](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-date-input--docs), [Select](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-select--docs), [Checkbox](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-checkbox--docs), [Radio group](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-radio-group--docs), [Switch](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-switch--docs), [File upload](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-file-upload--docs), [Search box](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-search-box--docs) |
| **Feedback** | [Inline alert](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-inline-alert--docs), [Toast](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-toast--docs), [Notification](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-notification--docs), [Modal](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-modal--docs), [Tooltip](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-tooltip--docs), [Loading](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-loading--docs) |
| **Content** | [Card](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-card--docs), [Table](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-table--docs), [Accordion](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-accordion--docs), [Tag](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-tag--docs) |
| **Navigation** | [Tabs](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-tabs--docs), [Breadcrumb](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-breadcrumb--docs), [Pagination](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-pagination--docs) |
| **Page layout** | [Layout shell](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-layout-shell--docs), [Digital stamp](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-digital-stamp--docs), [Navbar](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-navbar--docs), [Secondary header](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-secondary-header--docs), [Page header](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-page-header--docs), [Footer](https://ksaa-nlp.github.io/ng-dga/?path=/docs/components-footer--docs) |

## What is in this repository

| File | Content |
| --- | --- |
| [`docs`](docs) | The built documentation site. Its files are generated, so do not edit them here |
| [`assets`](assets) | Images of this page |
| [`LICENSE`](LICENSE) | License of the library |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | Third-party notices (Arabic) |

The development source code is not in this repository. To use the library, install the package from npm.

## Support

To report a problem or suggest an idea, [open an issue](https://github.com/ksaa-nlp/ng-dga/issues) or write to applications@ksaa.gov.sa.

## License

The library is available under the [MIT](LICENSE) license, and the included IBM Plex Sans Arabic font under OFL-1.1. The logo of the academy belongs to it and is not covered by the license.
