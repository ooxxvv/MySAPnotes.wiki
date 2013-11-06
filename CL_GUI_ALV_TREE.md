<!-- Version: 2 -->
<!-- Author: joeylee -->
[[PageOutline]]
{{{#!comment -------------------- 以上的部份是固定的，不要變動 -----
--------------------------------------- 在建立連結時，請標明連結的頁面類型，例如：[[wiki:WikiStart]]，而不要只用 [[WikiStart]] -----
}}}
# CL_GUI_ALV_TREE

## EXPORTING

## IMPORTING

## TABLES

## EXCEPTIONS

## Attributes
## Methods

## 程式碼
### 非常簡單的範本
  * 要自已建立一個空白的 Screen 100

{{{#!abap
DATA: lcl_alv TYPE REF TO cl_gui_alv_grid,
      t_flights TYPE STANDARD TABLE OF FLIGHTS.

SELECT * FROM flights INTO TABLE t_flights.

CREATE OBJECT lcl_alv
    EXPORTING I_PARENT = cl_gui_container=>screen0.

CALL METHOD lcl_alv->set_table_for_first_display
    EXPORTING
       I_STRUCTURE_NAME = 'FLIGHTS'
    CHANGING
       IT_OUTTAB = t_flights.

CALL SCREEN 100.
}}}

### 看起來比較可以用的範本，但沒試過
 * ALV Tree实现原理：
  * 创建一个 cl_gui_alv_tree对象，定义一个 treev_hhdr类型的数据，主要用来显示tree的Header信息。
  * 调用ALVtree的  SET_TABLE_FOR_FIRST_DISPLAY方法，调用ALV tree的 ADD_NODE方法逐行添加数据。

{{{#!abap
REPORT ztest20100902.

DATA: g_alv_tree         TYPE REF TO cl_gui_alv_tree,
    g_customer_container TYPE REF TO cl_gui_custom_container.

DATA: gt_sflight      TYPE sflight OCCURS 0,
      ok_code         LIKE sy-ucomm,
      save_ok         LIKE sy-ucomm.

START-OF-SELECTION.
  SET SCREEN 100.


*&---------------------------------------------------------------------*
*&      Module  STATUS_0100  OUTPUT
*&---------------------------------------------------------------------*
*       text
*----------------------------------------------------------------------*
MODULE status_0100 OUTPUT.
  SET PF-STATUS 'MAIN0100'.
*  SET TITLEBAR 'xxx'.
  IF g_alv_tree IS INITIAL.
    PERFORM init_tree.
  ENDIF.
  CALL METHOD cl_gui_cfw=>flush.
ENDMODULE.                 " STATUS_0100  OUTPUT
*&---------------------------------------------------------------------*
*&      Module  USER_COMMAND_0100  INPUT
*&---------------------------------------------------------------------*
*       text
*----------------------------------------------------------------------*
MODULE user_command_0100 INPUT.
  save_ok = ok_code .
  CLEAR ok_code.
  CASE save_ok .
    WHEN 'EXIT'.
      CALL METHOD g_alv_tree->free.
      LEAVE PROGRAM.
  ENDCASE.
ENDMODULE.                 " USER_COMMAND_0100  INPUT
*&---------------------------------------------------------------------*
*&      Form  init_tree
*&---------------------------------------------------------------------*
*       text
*----------------------------------------------------------------------*
*  -->  p1        text
*  <--  p2        text
*----------------------------------------------------------------------*
FORM init_tree .
  CREATE OBJECT g_customer_container
    EXPORTING
      container_name     = 'CUS_CON'
      .

  CREATE OBJECT g_alv_tree
    EXPORTING
      parent                      = g_customer_container
      node_selection_mode         =
cl_gui_column_tree=>node_sel_mode_single
      item_selection              = 'X'
      no_html_header              = 'X'
      .

  DATA: g_tree_header TYPE treev_hhdr.
  g_tree_header-heading = 'Month/Carrier/Date'.
  g_tree_header-tooltip = 'Flights in a month'.
  g_tree_header-width   = 30.

  CALL METHOD g_alv_tree->set_table_for_first_display
    EXPORTING
      i_structure_name    = 'SFLIGHT'
      is_hierarchy_header = g_tree_header
    CHANGING
      it_outtab           = gt_sflight.

  PERFORM create_hierarchy.
  CALL METHOD g_alv_tree->frontend_update.

ENDFORM.                    " init_tree
*&---------------------------------------------------------------------*
*&      Form  create_hierarchy
*&---------------------------------------------------------------------*
*       text
*----------------------------------------------------------------------*
*  -->  p1        text
*  <--  p2        text
*----------------------------------------------------------------------*
FORM create_hierarchy .
  DATA: ls_sflight TYPE sflight,
        lt_sflight TYPE sflight OCCURS 0,
        t_yyyymm(6) TYPE c,
        t_carrid LIKE sflight-carrid,
        t_yyyymm_last(6) TYPE c,
        t_carrid_last LIKE sflight-carrid.

  DATA: k_month TYPE lvc_nkey,
        k_carrid TYPE lvc_nkey,
        k_last TYPE lvc_nkey.

  SELECT * FROM sflight INTO TABLE lt_sflight UP TO 150 ROWS.
  SORT lt_sflight BY fldate+0(6) carrid fldate+6(2).

  LOOP AT lt_sflight INTO ls_sflight.
    t_yyyymm = ls_sflight-fldate+0(6).
    t_carrid = ls_sflight-carrid.

    IF t_yyyymm <> t_yyyymm_last.
      t_yyyymm_last = t_yyyymm.
      PERFORM addmonth USING t_yyyymm
                       CHANGING k_month .
      CLEAR t_carrid_last.
    ENDIF.

    IF t_carrid <> t_carrid_last.
      t_carrid_last = t_carrid.
      PERFORM addcarrid USING t_carrid k_month
                        CHANGING k_carrid.
    ENDIF.

    PERFORM addline USING ls_sflight k_carrid
                    CHANGING k_last.
  ENDLOOP.
ENDFORM.                    " create_hierarchy
*&---------------------------------------------------------------------*
*&      Form  AddMonth
*&---------------------------------------------------------------------*
*       text
*----------------------------------------------------------------------*
*      -->P_T_YYYYMM  text
*      <--P_K_MONTH  text
*----------------------------------------------------------------------*
FORM addmonth  USING    p_t_yyyymm TYPE c
               CHANGING p_k_month TYPE lvc_nkey.
  DATA: g_sflight TYPE sflight,
        l_node_text TYPE lvc_value.
  l_node_text = p_t_yyyymm.
  CALL METHOD g_alv_tree->add_node
    EXPORTING
      i_relat_node_key     = ''
      i_relationship       = cl_gui_column_tree=>relat_last_child
      is_outtab_line       = g_sflight
*      IS_NODE_LAYOUT       =
*      IT_ITEM_LAYOUT       =
      i_node_text          = l_node_text
    IMPORTING
      e_new_node_key       = p_k_month
*    EXCEPTIONS
*      RELAT_NODE_NOT_FOUND = 1
*      NODE_NOT_FOUND       = 2
*      others               = 3
          .
  IF sy-subrc <> 0.
*   MESSAGE ID SY-MSGID TYPE SY-MSGTY NUMBER SY-MSGNO
*              WITH SY-MSGV1 SY-MSGV2 SY-MSGV3 SY-MSGV4.
  ENDIF.
ENDFORM.                    " AddMonth
*&---------------------------------------------------------------------*
*&      Form  AddCarrid
*&---------------------------------------------------------------------*
*       text
*----------------------------------------------------------------------*
*      -->P_T_CARRID  text
*      -->P_K_MONTH  text
*      <--P_K_CARRID  text
*----------------------------------------------------------------------*
FORM addcarrid  USING    p_t_carrid TYPE  sflight-carrid
                         p_k_month TYPE lvc_nkey
                CHANGING p_k_carrid TYPE lvc_nkey.
  DATA: g_sflight TYPE sflight,
        l_node_text TYPE lvc_value.
  l_node_text = p_t_carrid.
  CALL METHOD g_alv_tree->add_node
    EXPORTING
      i_relat_node_key     = p_k_month
      i_relationship       = cl_gui_column_tree=>relat_last_child
      is_outtab_line       = g_sflight
*      IS_NODE_LAYOUT       =
*      IT_ITEM_LAYOUT       =
      i_node_text          = l_node_text
    IMPORTING
      e_new_node_key       = p_k_carrid
*    EXCEPTIONS
*      RELAT_NODE_NOT_FOUND = 1
*      NODE_NOT_FOUND       = 2
*      others               = 3
          .
  IF sy-subrc <> 0.
*   MESSAGE ID SY-MSGID TYPE SY-MSGTY NUMBER SY-MSGNO
*              WITH SY-MSGV1 SY-MSGV2 SY-MSGV3 SY-MSGV4.
  ENDIF.
ENDFORM.                    " AddCarrid
*&---------------------------------------------------------------------*
*&      Form  AddLine
*&---------------------------------------------------------------------*
*       text
*----------------------------------------------------------------------*
*      -->P_LS_SFLIGHT  text
*      -->P_K_CARRID  text
*      <--P_K_LAST  text
*----------------------------------------------------------------------*
FORM addline  USING    p_ls_sflight TYPE sflight
                       p_k_carrid TYPE lvc_nkey
              CHANGING p_k_last TYPE lvc_nkey.
  DATA: l_node_text TYPE lvc_value.
  l_node_text = p_ls_sflight-fldate.
  CALL METHOD g_alv_tree->add_node
    EXPORTING
      i_relat_node_key     = p_k_carrid
      i_relationship       = cl_gui_column_tree=>relat_last_child
      is_outtab_line       = p_ls_sflight
*      IS_NODE_LAYOUT       =
*      IT_ITEM_LAYOUT       =
      i_node_text          = l_node_text
    IMPORTING
      e_new_node_key       = p_k_last
*    EXCEPTIONS
*      RELAT_NODE_NOT_FOUND = 1
*      NODE_NOT_FOUND       = 2
*      others               = 3
          .
  IF sy-subrc <> 0.
*   MESSAGE ID SY-MSGID TYPE SY-MSGTY NUMBER SY-MSGNO
*              WITH SY-MSGV1 SY-MSGV2 SY-MSGV3 SY-MSGV4.
  ENDIF.
ENDFORM.                    " AddLine
}}}



{{{#!comment -------------------- 以下的部份是固定的，不要變動 -----
}}}
----------------------------------------------------------------------------------------------------------
 * [[wiki:tagClass]]