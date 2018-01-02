**Users**
- has_many: businesses (business_id, integer, optional)
- has_many: followed_businesses (through: businesses_i_love)
- has_many: reviews (reviews)
- email: string, required
- password_digest: string, required
- session_token: string, required
- first_name: string, required
- last_name: string, required
- birthday: date, optional
- business_owner: boolean, optional
- address: string, optional
- profile_picture: image, optional

**Businesses**
- belongs_to: owner (user_id, integer, required)
- has_many: followers (through businesses_i_love)
- has_many: categories (through business_categories)
- has_many: pictures (business_pictures)
- has_many: reviews (reviews)
- business_name: string, required
- price: integer, required
- address: string, required
- main_picture: image, required
- hours: date-time, required
- website: string, optional
- phone_number: string, required
- rating: integer, required
- neighborhood: string, required (maybe don't need this)
- delivery: boolean, required
- takeout: boolean, required

**Businesses I Love aka Favorites (Join)**
- has_many: users (users)
- has_many: businesses (businesses)
- user_id
- business_id

**Categories**
- has_many: businesses (through: business_categories)
- category_name: string, required

**Business Categories (Join)**
- belongs_to: business (businesses)
- belongs_to: categories (categories)
- business_id
- category_id

**Business Pictures**
- belongs_to: business (businesses)
- business_id
- image, image, required

**Reviews**
- belongs_to: author (user_id)
- belongs_to: business
- user_id
- business_id
- rating: integer, required
- review: text, required