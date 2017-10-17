> A component controls a patch of screen called a view.

![](https://github.com/songjein/new_console/blob/master/public/images/components.png)

# main 
> It is the root component to execute app module.
> * main.ts

# app.component
> `AppComponent` defines the layout of our application.
> * app.component.ts
>   * It has code to show the layout.
>   * The template(html) and style(css) for AppComponent are in this code.
>   * It calls `navbar`, `sidebar`, `tab-menu`, and `router-outlet`.

# proxy
> `ProxyComponent` is an empty component for page refreshing. Every routed components pass this component.
> * proxy.component.ts

# navbar
> `NavbarComponent` shows the selected dataverse and dataset.
> * navbar.component.ts
>   * The template(html) is in this code.
> * navbar.component.css

# sidebar
> `SidebarComponent` shows the list of dataverse and dataset.
> * sidebar.component.ts
> * sidebar.component.html

# tab
> `TabMenuComponent` shows the tab menu (browse/datatype/query/drop).
> * tab.component.ts
>   * It has 4 tabs and each tab has a router-link.

# browse
> `BrowseComponent` shows data of the selected dataset in the dataverse.
> * browse.component.ts
> * browse.component.html
> * browse.component.css

# datatype
> `DatatypeComponent` shows datatype of the selected dataset in the dataverse.
> * datatype.component.ts
> * datatype.component.html
> * datatype.component.css

# query
> Users can execute the query in `QueryComponent`.
> * query.component.ts
>   * It has editor (codemirror) to write some query.
> * query.component.html
> * query.component.css

# createdv
> `CreateDVComponent` has UI features for `CREATE DATAVERSE` operation.
> * createdv.component.ts
> * createdv.component.html
> * createdv.component.css

# createds
> `CreateDSComponent` has UI features for `CREATE DATASET` operation for the selected dataverse.
> * createds.component.ts
> * createds.component.html
> * createds.component.css

# createdt
> `CreateDTComponent` has UI features for `CREATE DATATYPE` operation for the selected dataverse.
> * createdt.component.ts
> * createdt.component.html
> * createdt.component.css

# drop
> `DropComponent` has UI features for `DROP DATAVERSE/DATASET/TYPE`.
> * drop.component.ts
> * drop.component.html
> * drop.component.css

# codemirror
> We integrated codemirror (using `ng2-codemirror`) with our application and modified for custom mode (sql++ highlighting). `codemirror.js(^5.23.0)` is included in the `index.html`.
> * codemirror.component.ts
