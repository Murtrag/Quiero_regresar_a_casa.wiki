# URL Structure
Below is a list of available URLs in the project:

## Backend URLs:
* **Admin view**

URL: `/admin/`

Description: URL for the admin view.

* **API authentication view**

URL: `/api-auth/`

Description: URL for the API authentication view.

* **API to get token**

URL: `/authentication/token/`

Description: URL to obtain a token.

* **API to refresh token**

URL: `/authentication/token/refresh/`

Description: URL to refresh a token.

* **Token API logout view**

URL: `/authentication/logout/`

Description: URL for logging out from the session.

* **Missing person API**

URL: `/missing-person/`

Description: URL for the missing person API.

* **Basic API**

URL: `/`

Description: URL for the basic API.

* **User API**

URL: `/profile/`

Description: URL for the user API.

Parameters:

<int:pk>: User identifier.

* **Footer API**

URL: `/footer/<str:country__country_code>/<str:language__country_code>/`

Description: URL for the footer API.

Parameters:

<str:country__country_code>: Country code.

<str:language__country_code>: Language code.

* **Motto API**

URL: `/motto/<str:language__country_code>/`

Description: URL for the motto API.

Parameters:

<str:language__country_code>: Language code.

* **Nav bar API**

URL: `/nav-bar/<str:country__country_code>/<str:language__country_code>/`

Description: URL for the nav bar API.

Parameters:

<str:country__country_code>: Country code.

<str:language__country_code>: Language code.

## Frontend URLs:

* **Core URLs**

backendURL: `http://83.128.215.51:81/`

frontendURL: `http://quiero-regresar.mx/`

* **Articles URLs**

b_backArticleDetailURL({category, country, language, pk})

Description: Generates the URL for article details.

Parameters:

category: Article category.

country: Country code.

language: Language code.

pk: Article identifier.

Main URLs

b_footerURL({country, language})

Description: Generates the URL for the footer.

Parameters:

country: Country code.

language: Language code.

