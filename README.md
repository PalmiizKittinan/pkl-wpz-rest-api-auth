# 🔐 PKL WPz REST API Authentication

![](https://img.shields.io/badge/Stable_Plugin_Version%20-v1.3.1%20-default)
![](https://img.shields.io/badge/Manual_Version%20-1.4.1%20-blue)<br>

🔗 WordPress Plugin Public URL: [https://wordpress.org/plugins/pkl-wpz-rest-api-auth](https://wordpress.org/plugins/pkl-wpz-rest-api-auth/)

---

## 📝 Description

PKL WPz REST API Authentication provides secure authentication for [WordPress REST API endpoints](https://developer.wordpress.org/rest-api/) using access tokens. Only registered users can generate tokens and access the API, giving you complete control over who can interact with your
WordPress site programmatically.

## ✨ Features

- 🔒 **Secure Token-based Authentication** - OAuth-style access tokens
- 🛡️ **Bearer Token Only** - `Authorization: Bearer <token>` is the sole supported method
- 👥 **User Management** - Admin interface to manage all access tokens
- 🔄 **Token Management** - Revoke, restore, or delete tokens
- 📊 **Admin Dashboard** - View all active and revoked tokens
- 🚀 **RESTful API** - Generate tokens via REST endpoint
- 🔧 **Easy Integration** - Works with existing WordPress REST API

## 📝 Requirements

- WordPress 5.0 or higher
- PHP 7.4 or higher
- Users must be registered in WordPress

## 🚀 Installation

1. Download the plugin files
2. Upload to `/wp-content/plugins/pkl-wpz-rest-api-auth/` directory
3. Activate the plugin through WordPress admin
4. Configure settings in **Settings → PKL REST API Auth**

## 🛠️ Configuration

### Plugin Settings

Go to **Settings → PKL REST API Auth** to:

- Enable/disable REST API authentication
- View API usage guide
- Manage access tokens

## 📊 Admin Interface

**The plugin provides three main tabs**

1. **Settings** - Configure authentication requirements
    - Enable/Disable REST API Authentication
2. **Access Tokens** - Manage all user tokens
    - View all generated tokens
    - Revoke tokens (disable access)
    - Restore revoked tokens
    - Delete tokens permanently
3. **API Guide** - Complete usage documentation

---

# 🎯 REST API Quick Start Guide

## 📋 Authentication Method

Only **Bearer Token** is supported. `X-API-Key` header, form-data `api_key` and `?api_key=` query parameter are rejected.

### Example

```text
GET /wp-json/wp/v2/posts
Authorization: Bearer pkl_wpz_abcd1234...
```

# 🌐 API Reference

> Use `<your_api_key>` for authenticating all API requests.

## 📖 API Usage Guide

1. 🔐 **Generate API Key**
    - Create an API key under `Users > Profile > REST API Access`.

2. 🚀 **Use API Key**
    - Send the API key as a Bearer token in the `Authorization` header:
      ```text
      Authorization: Bearer <your_api_key>
      ```

### 🎯 Example: JSON Request Body

#### Method: POST | `https://<your-wordpress-url>/wp-json/wp/v2/posts`

Authorization Header:

```text
Authorization: Bearer <your_api_key>
```

Request Header:

```text
Content-Type: application/json
```

JSON Body:

```json
{
  "title": "Lorem Ipsum",
  "content": "Maecenas sagittis convallis volutpat.",
  "status": "draft"
}
```

---

## 👨‍💻 Author

- GitHub: [@PalmiizKittinan](https://github.com/PalmiizKittinan)
- Plugin URI: [https://github.com/PalmiizKittinan/pkl-wpz-rest-api-auth](https://wordpress.org/plugins/pkl-wpz-rest-api-auth)

## 📄 License

This plugin is licensed under the [GPL v2 or later](https://www.gnu.org/licenses/gpl-2.0.html).  
You are free to modify and redistribute it under the same license.
