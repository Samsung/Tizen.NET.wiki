### Introduce to NUI based .NET MAUI Handlers for Tizen

The main difference between Xamarin.Forms and .NET MAUI in terms of supporting the Tizen platform is the underlying native UI framework to create .NET MAUI Handlers (and Xamarin.Forms Renderes). Xamarin.Forms supports [EFL](https://docs.tizen.org/application/native/guides/ui/efl/) Elementary, whereas .NET MAUI supports [NUI](https://docs.tizen.org/application/dotnet/guides/nui/overview/) (Natural User Interface).

The overall look and feel differences between EFL and NUI are as follows. 
![image](https://user-images.githubusercontent.com/1029134/186378443-255ada79-ff4c-47fb-ae29-46604201e954.png)

See the section below for more detailed differences.
- [.NET MAUI Controls](https://github.com/Samsung/Tizen.NET/wiki/_new#look-and-feel-difference-of-between-efl-and-nui-net-maui-controls)
- [.NET MAUI Core, Layouts, Compatibility and other UI concepts](https://github.com/Samsung/Tizen.NET/wiki/_new#look-and-feel-difference-of-between-efl-and-nui-net-maui-core-compatibility-and-other-ui-concepts)

### What is NUI?
NUI is Tizen UI Framework for building **rich** applications **even on low-end IoT devices**.

- C++ based highly optimized rendering engine(DALi).
  - Rendering thread, data oriented design
- Powerful animation and effects
  - Tween and key frame animation, vector animation (lottie, rive)
- Easy-to-customize UI components.

<img src="https://user-images.githubusercontent.com/1029134/186339699-db39b401-4295-4115-b0af-6d45731ea75c.png" width=640 />

Please refer to [here](https://docs.tizen.org/application/dotnet/guides/nui/overview/) for more details. 


***


### Look and feel difference of between EFL and NUI (.NET MAUI Controls)

| Controls | EFL backend | NUI Backend |
| --- | --- | --- |
|Activity Indicator|<img src="https://user-images.githubusercontent.com/1029134/186343577-1cf6bc92-174a-43b1-9758-3e2effa29319.png" width=300/>| <img src="https://user-images.githubusercontent.com/1029134/186342304-f3bec5ba-4ff9-4c53-86d6-0e095df7423b.png" width=300/>|
|Button|<img src="https://user-images.githubusercontent.com/1029134/186344060-03beff54-27cd-4c24-8a07-3c5de473f83c.png" width=300/>|<img src="https://user-images.githubusercontent.com/1029134/186344025-7dba4077-8221-4fa0-8b12-9419ced0c2c0.png" width=300/>|
|Button|![image](https://user-images.githubusercontent.com/1029134/186344997-435dd473-0325-4098-b979-3a129461971f.png)|![image](https://user-images.githubusercontent.com/1029134/186344917-e582a359-3d0a-48ac-abb2-e3a46e40cb0e.png)|
|Button|![image](https://user-images.githubusercontent.com/1029134/186345079-09c892af-5f74-4c3e-849f-0da2e3d3ae2a.png)|![image](https://user-images.githubusercontent.com/1029134/186344949-ec1bdfd6-2abf-4ebe-9056-9c73a00f07a7.png)|
|Button|![image](https://user-images.githubusercontent.com/1029134/186345105-badcb77f-6978-466f-bfab-b11b832e23c2.png)|![image](https://user-images.githubusercontent.com/1029134/186344971-5c15d05f-2572-43d7-ae98-249a6ed5de87.png)|
|CheckBox|![image](https://user-images.githubusercontent.com/1029134/186346343-fcf529de-4ea7-46a9-ae44-8e1930cc73ab.png)|![image](https://user-images.githubusercontent.com/1029134/186346314-1ab48594-dcf2-45a1-8a5a-44579c98e92f.png)|
|CarouselView| Not Supported | ![image](https://user-images.githubusercontent.com/1029134/186346579-0eccf130-8ded-4d45-b002-c72f5148f90a.png)| 
|DatePicker|![image](https://user-images.githubusercontent.com/1029134/186346857-11f19688-324d-41f9-8b3f-4345351c66c3.png)|![image](https://user-images.githubusercontent.com/1029134/186346805-fdbb6fe6-1dfe-47ef-945c-746dd6aae851.png)|
|DatePicker|![image](https://user-images.githubusercontent.com/1029134/186346881-6be8fe7d-2b0f-4fc9-9506-8cc1845455c0.png)|![image](https://user-images.githubusercontent.com/1029134/186346825-e3c6d5df-2d37-4ffa-8ec4-6003c9526aa6.png)|
|Editor|![image](https://user-images.githubusercontent.com/1029134/186347345-639e1651-67b3-4d46-a57b-0ed572e17183.png)|![image](https://user-images.githubusercontent.com/1029134/186347371-01432dd5-99c5-4a01-ac6d-e8783b3431bb.png)|
|Entry|![image](https://user-images.githubusercontent.com/1029134/186347904-e8981e19-5a27-4804-b40a-54fc6258e60f.png)|![image](https://user-images.githubusercontent.com/1029134/186347879-14ac9aff-d53a-4527-b64c-563416e962a4.png)|
|Image|![image](https://user-images.githubusercontent.com/1029134/186348209-7cca8c11-d4e4-4d34-9d28-a2bc29345475.png)|![image](https://user-images.githubusercontent.com/1029134/186348168-de840942-e704-4f10-894e-415ed3667bf6.png)|
|ImageButton|![image](https://user-images.githubusercontent.com/1029134/186348587-b2b71739-c705-4fd4-852a-3484c8d3fb56.png)|![image](https://user-images.githubusercontent.com/1029134/186348562-4402880d-0f88-404b-a72e-3247b0d8c0b1.png)|
|IndicatorView| Not Supported | ![image](https://user-images.githubusercontent.com/1029134/186348748-551bea53-aa3b-41b2-9079-3de8d52d1075.png)|
|Label|![image](https://user-images.githubusercontent.com/1029134/186349819-851ada15-1ace-4399-a778-eea9efcab25f.png)|![image](https://user-images.githubusercontent.com/1029134/186349876-7056423f-7a9a-433f-9d3b-6a8939ba9713.png)|
|Label|![image](https://user-images.githubusercontent.com/1029134/186349925-39538933-1186-4591-990e-99ed35b5b557.png)|![image](https://user-images.githubusercontent.com/1029134/186349961-86841fe7-67a7-4b4d-ae2f-cdef746bb5a9.png)|
|Picker|![image](https://user-images.githubusercontent.com/1029134/186354927-8e34a37e-32ef-4ac1-acbf-44a4869d4219.png)|![image](https://user-images.githubusercontent.com/1029134/186354865-66cedb2b-fe9c-48bc-b6f5-5129421b1274.png)|
|Picker|![image](https://user-images.githubusercontent.com/1029134/186355008-7533b860-8503-4aca-ac08-235a676991b0.png)|![image](https://user-images.githubusercontent.com/1029134/186354972-c654c9e8-44a6-4813-beb7-3f8d6344f12e.png)|
|ProgressBar|![image](https://user-images.githubusercontent.com/1029134/186355425-9a799fca-9173-42af-91fb-d0ee1f345fc3.png)|![image](https://user-images.githubusercontent.com/1029134/186355465-71c3dd2a-a2f4-47e6-b854-da4ad384ce1e.png)|
|RadioButton|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186355741-189d9147-3877-4362-af17-9427beb6b157.png)|
|RadioButton|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186355788-349196c4-447d-4a77-a04e-9f5a0567d9d4.png)|
|RadioButton|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186355826-a984f9bc-ac01-42c7-81a5-ce0a8cdd7526.png)|
|RefreshView|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186355976-81fc627a-e41b-4926-a40d-8c786e9aa149.png)|
|SearchBar|![image](https://user-images.githubusercontent.com/1029134/186356185-e1f13b74-ae28-437d-934d-5fc0c773c3ea.png)|![image](https://user-images.githubusercontent.com/1029134/186356222-148b7a15-0821-43fc-9a61-6e93608c11df.png)|
|SearchBar|![image](https://user-images.githubusercontent.com/1029134/186356255-1ad81823-5f26-4ff3-acb1-930cdded9501.png)|![image](https://user-images.githubusercontent.com/1029134/186356282-21ab0ddd-6071-41e8-bd68-cd4204fe11db.png)|
|Slider|![image](https://user-images.githubusercontent.com/1029134/186356433-64590035-fe9b-4679-948c-ad55911c7252.png)|![image](https://user-images.githubusercontent.com/1029134/186356457-71f7df79-d2b1-4155-9bdd-811b9f8662cb.png)|
|Stepper|![image](https://user-images.githubusercontent.com/1029134/186356529-f410a8a3-d394-4905-a334-ea691fa4e730.png)|![image](https://user-images.githubusercontent.com/1029134/186356577-e2555b7d-5319-4864-ac10-cffd905440f4.png)|
|Switch|![image](https://user-images.githubusercontent.com/1029134/186356848-8ab920a0-9b0f-43b7-a667-e272a57151ba.png)|![image](https://user-images.githubusercontent.com/1029134/186356890-8377efb2-05e6-4cb0-8615-567300f75e8b.png)|
|Switch|![image](https://user-images.githubusercontent.com/1029134/186356908-6c2c8874-1846-4977-b5c3-95f23186631c.png)|![image](https://user-images.githubusercontent.com/1029134/186357003-0b978645-0d03-4041-8ace-2ac35aebf5eb.png)|
|TimePicker|![image](https://user-images.githubusercontent.com/1029134/186358485-91244f43-72d3-4b32-bd00-7afa92613c29.png)|![image](https://user-images.githubusercontent.com/1029134/186358516-2817ed55-fe44-4304-b9cc-f9954ca4a575.png)|
|TimePicker|![image](https://user-images.githubusercontent.com/1029134/186358536-49fa5eb0-f4ee-4cf1-aa04-fa34b2eb856c.png)|![image](https://user-images.githubusercontent.com/1029134/186358574-b2a50380-0518-4bcd-ad1e-7d5ff30342e2.png)|
|WebView|![image](https://user-images.githubusercontent.com/1029134/186358741-c8a2ae3d-5693-488b-aba4-6aea6ceb4f31.png)|![image](https://user-images.githubusercontent.com/1029134/186358759-743789d5-63d9-405f-9376-8cd11b9bcf8b.png)|

### Look and feel difference of between EFL and NUI (.NET MAUI Core, Compatibility and other UI concepts)

| Views | EFL backend | NUI Backend |
| --- | --- | --- |
|AbsoluteLayout|![image](https://user-images.githubusercontent.com/1029134/186375054-29617b20-ba69-48b4-8ee5-f6fa37249106.png)|![image](https://user-images.githubusercontent.com/1029134/186375068-c69be9f9-ba33-4475-b0d1-373c7bd291e7.png)|
|BlazorWebView|![image](https://user-images.githubusercontent.com/1029134/186358876-3afc8072-03c4-44c9-9623-5d767431b636.png)|![image](https://user-images.githubusercontent.com/1029134/186358909-1646d2ec-2a29-4fb2-96c8-0b7e291ec6b5.png)|
|Brush|![image](https://user-images.githubusercontent.com/1029134/186367299-846bb731-6b6b-4768-92ea-bf6fbbcb65af.png)|![image](https://user-images.githubusercontent.com/1029134/186367394-ed912305-6ba3-49df-942e-ce438f05243f.png)|
|ContentPage|![image](https://user-images.githubusercontent.com/1029134/186367258-18619744-c64a-46a5-9b40-af829270d768.png)|![image](https://user-images.githubusercontent.com/1029134/186367276-4ac7d78e-b455-4cdd-a86e-2230febd11c9.png)|
|ContentView|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186367617-d812b1d6-ae29-4271-9637-21cbc9273b12.png)|
|Clip|![image](https://user-images.githubusercontent.com/1029134/186367411-92fd41da-a087-4925-8233-34bf27ce36f6.png)|![image](https://user-images.githubusercontent.com/1029134/186367421-9d675273-9ed9-4f73-b0a7-9045b4d259f2.png)|
|DisplayAlerts|![image](https://user-images.githubusercontent.com/1029134/186358996-faefbe04-8aab-469a-bd9e-2c6e0072e09f.png)|![image](https://user-images.githubusercontent.com/1029134/186359026-23ca16ba-0a31-4ddf-b9fc-44baa50d4753.png)|
|DisplayActionSheet|![image](https://user-images.githubusercontent.com/1029134/186367222-b5bb7feb-6472-4d32-ac9d-8151e5f637a8.png)|![image](https://user-images.githubusercontent.com/1029134/186367240-2914177f-46f9-4da0-8900-114ff4886c35.png)|
|DisplayPrompt|![image](https://user-images.githubusercontent.com/1029134/186367161-e62119c3-3c2e-4eaa-8108-1bfe7f60b80d.png)|![image](https://user-images.githubusercontent.com/1029134/186367182-93dd734c-1049-470a-8dbf-e75038be633e.png)|
|FlexLayout|![image](https://user-images.githubusercontent.com/1029134/186375126-001fb4e8-f2d4-41ca-92ca-574fc33da5c6.png)| ![image](https://user-images.githubusercontent.com/1029134/186375146-7cd7fbdf-b573-4f54-84b7-529b040615dc.png)|
|FlyoutView|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186367508-f96ee8d0-1f22-4849-9ffb-d86c1fa7316e.png)|
|Fonts|![image](https://user-images.githubusercontent.com/1029134/186374484-d5dabf93-5a63-4c6d-8d77-12fb89103d9c.png)|![image](https://user-images.githubusercontent.com/1029134/186374523-f7e3ca1a-7e2b-40ad-961d-0c5c0d48e6d1.png)|
|GraphicsView|![image](https://user-images.githubusercontent.com/1029134/186374369-d78a0bbf-5c2c-41b6-a16a-517b8b7f04e1.png)|![image](https://user-images.githubusercontent.com/1029134/186374392-ab388b03-a7ce-40c7-9502-79eda2db1a6c.png)|
|Grid|![image](https://user-images.githubusercontent.com/1029134/186375090-0f3fa573-464d-4e64-95d8-6ea178266c76.png)|![image](https://user-images.githubusercontent.com/1029134/186375115-54e86518-1af4-439a-9bfe-6dd6ceb62315.png)|
|ListView|![image](https://user-images.githubusercontent.com/1029134/186367718-d4e158ae-d7b4-4c10-bf68-a9c925c6b68b.png)|![image](https://user-images.githubusercontent.com/1029134/186367737-ce8f68b3-288c-4c82-9644-75244aa8e161.png)|
|ListView|![image](https://user-images.githubusercontent.com/1029134/186367804-81f7f9c7-b984-47bb-aa03-3d7af1ce87f4.png)|![image](https://user-images.githubusercontent.com/1029134/186367839-8c64b070-8008-4e37-991e-544def919ad0.png)|
|Modal Page|![image](https://user-images.githubusercontent.com/1029134/186367438-c98f1026-90df-4e15-8307-6388a09ff87a.png)|![image](https://user-images.githubusercontent.com/1029134/186367464-7b7b2086-8d02-48cc-9ea6-e838ff81df3d.png)|
|ScrollView|![image](https://user-images.githubusercontent.com/1029134/186375032-92ba03eb-94ba-4113-9f59-21b17d6f0a13.png)|![image](https://user-images.githubusercontent.com/1029134/186375005-ac2f9826-992c-4e8f-b711-2c12def7b15b.png)|
|Shadow|![image](https://user-images.githubusercontent.com/1029134/186367631-4e5ab13d-fe17-439c-afa4-c16fcb96bf54.png)|![image](https://user-images.githubusercontent.com/1029134/186367656-8098a9ec-eb1f-4031-a967-f3f686aed98f.png)|
|TableView|![image](https://user-images.githubusercontent.com/1029134/186367866-5e0f0e66-2d2f-4a34-90a9-b1aa9ee24ac3.png)| ![image](https://user-images.githubusercontent.com/1029134/186367848-1c623305-d135-4845-963c-f5790f41ae41.png)|
|TemplatedView|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186374764-07b9df42-acda-4fb6-b245-901c1e633c70.png)|
|Transformations|![image](https://user-images.githubusercontent.com/1029134/186367663-55e96911-2d34-49c5-8ef5-20cb2a7ee018.png)|![image](https://user-images.githubusercontent.com/1029134/186367689-b33c90e7-7289-4fbb-8b93-49b04ec95a86.png)|
|Triggers|![image](https://user-images.githubusercontent.com/1029134/186374409-3a9d8cbe-033d-4074-a175-7c24b9779ef2.png)|![image](https://user-images.githubusercontent.com/1029134/186374452-234717df-e291-4434-896a-6bf32826dc51.png)|
|VisualStates|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186374552-633bf02e-5da7-4a0b-99ab-852d6ccc06de.png)|
|Adorner|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186374668-c02ad378-060d-4b43-90d0-b22d9a962954.png)|
|Visual Diagnostics|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186374710-429c2391-2476-47ea-abdb-0e8c6bba1436.png)|
|Window Overlay|Not Supported|![image](https://user-images.githubusercontent.com/1029134/186374741-0e40fd62-82c2-4715-aa78-c7aa653200a2.png)|
|Z-Index|![image](https://user-images.githubusercontent.com/1029134/186374839-adc5e4ba-7288-42d0-be38-8d38f66dba9a.png)|![image](https://user-images.githubusercontent.com/1029134/186374884-09329147-195b-42c7-a0b9-f0f0365be594.png)|
