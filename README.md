# shadcn/ui Jalali Calendar Registry

A collection of reusable Persian/Jalali calendar components for projects using [shadcn/ui](https://ui.shadcn.com).

## Components

- **JalaliCalendar** — a Jalali calendar built on [React Day Picker](https://daypicker.dev/)
- **JalaliDatePicker** — a date picker with a popover
- **JalaliDatePickerWithRange** — a date-range picker with a popover

## Live demo

Explore the components and registry at [calendar.jbrave.ir](https://calendar.jbrave.ir).

## Installation

The registry is published at:

```text
https://calendar.jbrave.ir/r/<component-name>.json
```

Install the components with the current shadcn CLI:

```bash
npx shadcn@latest add https://calendar.jbrave.ir/r/jalali-calendar.json
npx shadcn@latest add https://calendar.jbrave.ir/r/jalali-date-picker.json
npx shadcn@latest add https://calendar.jbrave.ir/r/jalali-date-picker-with-range.json
```

The date-picker components also use the Jalali calendar component and shadcn/ui's Button and Popover components. The registry declares the required dependencies.

## Dependencies

The components use:

- `react-day-picker`
- `date-fns-jalali`
- shadcn/ui Button
- shadcn/ui Popover (for the date-picker components)

## Development

This repository contains the registry source and its Next.js demo application.

```bash
pnpm install
pnpm dev
```

To build the registry:

```bash
pnpm registry:build
```

## Contributing

Issues and pull requests are welcome. Please describe the problem or proposed change clearly.

## License

MIT — see [LICENSE](./LICENSE).
