# Uspolis Admin Frontend 🏛

This is the documentation for the frontend of Uspolis Admin application, made in [```React```](https://react.dev)

## Running
Make sure that you have [Node.js](https://nodejs.org/en/) installed

Clone the repository:
```bash
git clone https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend.git
```

Install the dependencies:
```bash
npm install
```

Start the project:
```bash
npm start
```
## Libraries

The main library used is [```Chakra UI```](https://chakra-ui.com), that is a component library for React. 
For data visualization we use [```TanStack```](https://tanstack.com) library, specifically is used a datatable maded with the [```TanStack Table```](https://tanstack.com/table/v8).
Finally for allocation visualization, is used [```Fullcalendar```](https://fullcalendar.io) library, either standard views and custom views are used.

<img src="https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/1e93e285-6e26-454b-9102-46f350afa4ac" width="250" alt="Chakra UI Logo">

<img src="https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/8ae35b9a-90e3-46f0-99df-22a756c61100" width="250" alt="TanStack Logo">

<img src="https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/1a41ed48-1923-4dea-954d-2ac99ce72152" width="250" height="130" alt="FullCalendar Logo">

## Design patterns

### Colors

Main colors used are:

**Uspolis-Blue**: #408080 \
**Uspolis-Gray**: #CCCCCC 


![Uspolis-Blue](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/6186b22a-3390-43dd-9f0e-fd49180acd4e)
![Uspolis-Gray](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/446d1940-7fa1-440e-8244-76d0a2f19f75)


Otherwise we use colour scheme in components that are from Chakra.

### Font-Family

Ubuntu and Sans-serif

### Icons

Is used [```IconButton```](https://chakra-ui.com/docs/components/icon-button/usage) in several pages, the source of icons is from [```ReactIcons```](https://react-icons.github.io/react-icons/), particullary we use [```Bootstrap Icons```](https://react-icons.github.io/react-icons/icons/bs/), here is the list of icons used:

**BsFillPenFill** with yellow colorScheme for edit button

![BsFillPenFill](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/3e8856d1-d11b-4274-ac4b-0b7a7d5ba43d)

**BsFillTrashFill** with red colorScheme for delete button

![BsFillTrashFill](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/f77d3d80-5de9-42c3-b016-65fe11e2dde2)

**BsClipboardCheck** with Uspolis-Blue for preferences button

![BsClipboardCheck](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/979dbd0e-f59c-4297-a5df-5cbb2b6a28e6)

**BsCalendarDateFill** with teal colorScheme for allocation button

![BsCalendarDateFill](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/51f7e5fc-0e6c-4530-97bf-17e61bc5f182)


### Feedbacks

For feedbacks messages we use [```Toast```](https://chakra-ui.com/docs/components/toast/usage), we use success and errors toasts for giving the user a feedback after create/edit/delete a class, classroom etc.

The configuration used: 

```bash
const toast = useToast();

const toastSuccess = (message: string) => {
  toast({
    position: 'top-left',
    title: 'Sucesso!',
    description: message,
    status: 'success',
    duration: 3000,
    isClosable: true,
  });
};

const toastError = (message: string) => {
  toast({
    position: 'top-left',
    title: 'Erro!',
    description: message,
    status: 'error',
    duration: 3000,
    isClosable: true,
  });
};
```

And the result is:

![ExampleSuccessToast](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/29e6850c-95a1-4932-963b-937fdabd08fb)
![ExampleErrorToast](https://github.com/PCS-Poli-USP/USPolis-Admin-Frontend/assets/109106987/5de5d9be-bab8-4669-bf74-bbd08e489c16)
