**Users**
has_many: businesses (business_id, integer, optional)
- username: string, required
- password_digest: string, required
- session_token: string, required
- first_name: string, optional
- last_name: string, optional
- business_owner: boolean, optional
- address: string, optional
- profile_picture: image, optional

**Businesses**
belongs_to: owner (user_id, integer, required)
has_many: followers
has_many: pictures
- business_name: string, required
- price: integer, required
- categories
- address: string, required
- main_picture: image, required
- hours: date-time, required
- website: string, optional
- phone_number: string, required
- rating: integer, required

**Businesses I Love aka Favorites (Join)**
- user_id
- business_id

**Categories**
- category_name: string, required

**Business Pictures**
- business_id
- image_id
- image