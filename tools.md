# Workspace tool index / فهرس أدوات مساحة العمل

Reference snapshot of named tools on the Run OSS workspace connector (server 1.5.0). This is a lookup index, not a permission list or a complete runtime schema. Additional workspace-management actions are registered at runtime. Call `tools/list` through its final page to discover the current set and arguments.

هذه قائمة مرجعية بالأسماء وليست قائمة صلاحيات. اقرأ جميع صفحات `tools/list` لمعرفة الأدوات ومدخلاتها في الاتصال الحالي.

[Connection guide](README.md) · [دليل الاتصال](README.ar.md)

## Analytics

- `describe_analytics_table`
- `list_analytics_tables`
- `run_analytics_query`

## Apify

- `abort_apify_run`
- `get_apify_actor`
- `get_apify_run`
- `get_apify_run_results`
- `run_apify_actor`
- `search_apify_actors`
- `stage_apify_run_import`

## Attendance

- `assign_user_schedule`
- `get_attendance_summary`
- `get_time_off`
- `get_user_attendance_timeline`
- `get_user_schedule`
- `list_holidays`
- `list_schedule_templates`
- `list_time_off`
- `remove_time_off`
- `remove_user_schedule`
- `set_time_off`

## Clinic

- `book_clinic_appointment`
- `cancel_clinic_appointment`
- `find_clinic_slots`
- `get_clinic_calendar`
- `get_clinic_settings`
- `get_clinic_worklist`
- `get_encounter_timeline`
- `get_patient_file`
- `list_clinic_services`
- `reschedule_clinic_appointment`

## Customers

- `create_customer`
- `get_customer`
- `list_customer_types`
- `update_customer_profile`

## Discounts

- `get_discount`
- `list_discounts`
- `preview_order_pricing`
- `save_discount_draft`

## Function Types

- `get_function_type_configuration`
- `list_function_types`
- `upsert_function_type_option`

## Imports

- `apply_import`
- `get_import_request`
- `list_import_requests`
- `list_import_rows`
- `set_import_row_inclusion`

## Improvement

- `cancel_service_request`
- `decide_improvement_quote`
- `dismiss_improvement_opportunity`
- `get_business_overview`
- `get_service_request`
- `list_improvement_opportunities`
- `record_business_context`
- `record_business_rule_decision`
- `run_business_check`
- `submit_service_request`
- `update_improvement_settings`
- `verify_improvement_outcome`

## Items

- `bulk_create_items`
- `create_item`
- `create_item_category`
- `describe_item_configuration`
- `get_item`
- `get_item_import_status`
- `get_item_stock`
- `list_item_categories`
- `list_items`
- `set_item_stock_targets`
- `update_item`
- `update_item_category`

## Knowledge

- `create_knowledge_article`
- `get_document_template`
- `get_knowledge_article`
- `list_document_templates`
- `list_knowledge_types`
- `search_knowledge_articles`
- `update_knowledge_article`

## Leads

- `add_lead_note`
- `assign_lead`
- `change_lead_status`
- `get_lead`
- `search_leads`
- `update_lead`

## Loyalty

- `get_customer_loyalty`

## Marketing

- `get_campaign`
- `get_marketing_initiative`
- `get_marketing_settings`
- `get_social_post`
- `list_campaigns`
- `list_marketing_initiatives`
- `list_marketing_insights`
- `list_social_accounts`
- `list_social_posts`
- `preview_campaign_audience`
- `save_social_post_draft`
- `save_whatsapp_campaign_draft`
- `send_campaign`
- `update_whatsapp_campaign_draft`

## Orders

- `get_order`
- `search_orders`

## Purchasing

- `create_purchase_order_draft`
- `get_purchase_order`
- `get_supplier`
- `get_supplier_statement`
- `list_purchase_orders`
- `list_suppliers`
- `update_purchase_order_draft`

## Quotes

- `create_sales_quote_draft`
- `get_sales_quote`
- `list_sales_quotes`
- `update_sales_quote_draft`

## Request Forms

- `create_request_form`
- `create_request_form_test_copy`
- `get_request_form`
- `list_request_form_versions`
- `list_request_forms`
- `publish_request_form`
- `restore_request_form_version`
- `update_request_form`

## Request Forms / Api

- `create_request_form_api_token`
- `enable_request_form_api`
- `get_request_form_api_kit`

## Requests

- `get_request`
- `search_requests`

## Saved Analytics

- `get_dashboard`
- `list_dashboards`
- `list_saved_questions`
- `run_saved_question`
- `save_dashboard`
- `save_saved_question`
- `update_dashboard`
- `update_saved_question`

## Tasks

- `add_task_comment`
- `get_task`
- `search_tasks`
- `update_task_status`

## Tickets

- `add_ticket_comment`
- `get_ticket`
- `list_ticket_types`
- `search_tickets`

## Whatsapp / Channels

- `get_whatsapp_business_profile`
- `get_whatsapp_business_username`
- `get_whatsapp_number_status`
- `get_whatsapp_setup_link`
- `list_whatsapp_numbers`
- `reserve_whatsapp_business_username`
- `update_whatsapp_business_profile`

## Whatsapp / Chatbots

- `describe_whatsapp_chatbot_schema`
- `get_whatsapp_chatbot`
- `list_whatsapp_chatbots`
- `list_whatsapp_interactive_menus`
- `list_whatsapp_interactive_messages`
- `save_whatsapp_chatbot`
- `save_whatsapp_interactive_menu`
- `save_whatsapp_interactive_message`
- `set_whatsapp_chatbot_active`
- `set_whatsapp_interactive_menu_active`
- `validate_whatsapp_chatbot`

## Whatsapp / Inbox

- `assign_whatsapp_chat`
- `close_whatsapp_chat`
- `get_whatsapp_chat`
- `search_whatsapp_chats`
- `take_whatsapp_chat`

## Whatsapp / Send

- `get_whatsapp_message_status`
- `list_sendable_whatsapp_templates`
- `send_whatsapp_template`
- `send_whatsapp_text`

## Whatsapp / Templates

- `create_whatsapp_template_revision`
- `delete_whatsapp_template`
- `describe_whatsapp_template_rules`
- `get_whatsapp_template`
- `list_whatsapp_templates`
- `preview_whatsapp_template`
- `submit_whatsapp_template`
- `sync_whatsapp_templates`

## Workflows

- `create_workflow_test_copy`
- `describe_workflow_building_blocks`
- `dry_run_workflow`
- `get_workflow`
- `list_workflow_versions`
- `publish_workflow`
- `restore_workflow_version`
- `save_workflow_draft`

## Workspace and shared operations

- `confirm_customer_contact_change`
- `create_follow_up_task`
- `get_customer_activity`
- `list_orders_needing_action`
- `list_workspaces`
- `request_customer_contact_change`
- `search_customers`
