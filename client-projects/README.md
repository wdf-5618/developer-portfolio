# Client website builds

Three separate React/Vite frontends are being built in this folder. The intent is to create practical business websites, not fictional demo records. Reusable patterns were reviewed from ServiceSlot, HelpDesk Lite, ClientBrief, QuickQuote and FeedbackPulse.

## Shared implementation approach

- Each site is its own Vite application in a separate subfolder.
- Each has its own visual identity and content module.
- Contact forms validate input and can call an HTTPS endpoint configured through a public VITE_*_ENDPOINT variable.
- No API secrets or private credentials are placed in frontend code.
- When an endpoint is not configured, the form generates copyable enquiry text and clearly says nothing was sent.
- Enquiry details are not written to localStorage.
- Real booking, order acceptance, payment and customer notifications are not claimed without a backend integration.
- All builds are private review deployments with Vercel SSO and noindex; they are not public business launches.

## 1. Aung Myint Mo Private High School

Path: aung-myint-mo-school/

Implemented:
- Responsive school information website.
- Learning approach, admissions steps and FAQ.
- Parent/guardian enquiry form.
- No fabricated grades, fees, dates, address or contact details.
- Enquiry endpoint: VITE_SCHOOL_ENQUIRY_ENDPOINT.

Owner must confirm:
- Correct official school name, campus address and map location.
- Phone, email, messaging channel and enquiry recipient.
- Classes/levels offered, curriculum, admission requirements and dates.
- Fees, payment policy and required documents.
- Approved school photographs, logo and any teacher/facility information.
- Approved descriptions of the school's real teaching approach and programmes.

## 2. Smart Body Gym

Path: smart-body-gym/

Implemented:
- Responsive gym website with separate brand direction.
- Training enquiry categories and membership enquiry pathways.
- FAQ and contact form.
- No fabricated opening hours, prices, coach names, timetable or location.
- Enquiry endpoint: VITE_GYM_ENQUIRY_ENDPOINT.

Owner must confirm:
- Exact address, phone, email, messaging channel and map location.
- Opening hours and holiday schedule.
- Facilities and equipment available.
- Actual programmes, group classes and timetable.
- Coach names, qualifications and approved photos.
- Membership types, rates, joining fees, payment cycle and cancellation terms.
- Trial session and personal coaching availability.

## 3. Jamy Cafe Shop

Path: jamy-cafe-shop/

Implemented:
- Responsive cafe story and visit website.
- Data-driven menu structure with category filtering.
- Menu remains unpublished and visibly unpopulated until real items are supplied.
- Visit/order enquiry form. It does not accept an order, reserve a table or take payment.
- No fabricated location, menu, price, hours or dietary claim.
- Enquiry endpoint: VITE_CAFE_ENQUIRY_ENDPOINT.

Owner must confirm:
- Exact cafe name/brand spelling, address, map location and contact details.
- Opening hours, dine-in, takeaway and delivery options.
- Complete current menu including item names, descriptions, sizes, add-ons, prices and currency.
- Ingredient and allergen information, preparation and cross-contact notes.
- Approved product/interior photos and rights to use them.
- Table booking and order acceptance rules, cut-off times, payment methods and cancellation/refund policy.

## Before any public launch

1. Get written owner approval for name, copy, images, public contact information and business policies.
2. Configure a secure HTTPS enquiry endpoint. It should validate all fields, rate-limit requests, protect against spam, and send messages only to an authorised business recipient.
3. Test successful delivery, endpoint failures, duplicate submission, spam handling and mobile layouts.
4. Confirm privacy notice, consent/retention approach and jurisdiction-specific requirements before collecting customer or student information.
5. Remove preview-only notices and update indexing only after the owner approves the public site and the backend has been tested.

These folders are source code foundations. A successful frontend build does not mean a business has commissioned, approved or launched the website.
