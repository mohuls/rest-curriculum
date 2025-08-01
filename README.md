# Django REST Framework Beginner Curriculum (Function-Based Views)

## Total Classes: 9

---

## Class 1: Setup & Basics
- Install Python, pip, virtualenv
- Create virtual environment and install Django + DRF
- Create project and first app
- Setup URLs and simple APIView (Function-Based View)
- Return JSON response manually
- Tools: Postman or Thunder Client

---

## Class 2: Serializers & Basic CRUD (FBVs)
- Create a model (e.g., Student: name, age)
- Create serializer
- Write CRUD APIs using FBVs: list, retrieve, create, update, delete
- Use `@api_view()` decorator
- Use status codes: `status.HTTP_200_OK`, `status.HTTP_201_CREATED`, etc.

---

## Class 3: Relational Models & Nested Serializers
- Create models: Student, Course (ForeignKey or ManyToMany)
- Write serializers for both (with `depth=1`)
- Create API to list students with enrolled courses
- POST API with related data

---

## Class 4: Serializer Method Fields
- Add method fields in serializer (e.g., total_courses, full_name)
- Use `SerializerMethodField` with `get_` functions
- Return computed or formatted data
- Show read-only field usage

---

## Class 5: JWT Auth with SimpleJWT
- Install and configure `djangorestframework-simplejwt`
- Create User model (optional)
- Register/login API using token
- Protect APIs using `@permission_classes([IsAuthenticated])`
- Add token to Postman headers

---

## Class 6: CORS Setup + File Upload API
- Install `django-cors-headers`
- Allow localhost frontend
- Create File model: `title`, `file`
- Upload file API with `request.FILES`
- Save file to media folder
- Serve uploaded files in development

---

## Class 7: File Response API
- Create download API using `FileResponse`
- Set proper headers to download
- Return uploaded file to frontend by ID

---

## Class 8: Status Codes & Custom Responses
- Return different status codes for different outcomes
- Custom success/error responses
- Use `Response(data, status=status_code)`
- Example: 400 Bad Request, 404 Not Found, etc.

---

## Class 9: Mini Frontend + API Integration
- Use a simple HTML + JS page (one-page)
- Fetch data from API
- Submit POST/PUT/DELETE using `fetch` or `axios`
- Display uploaded files
- Display relational data

---
