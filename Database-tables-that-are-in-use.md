# Database tables that are in use
These are the all the tables that system uses in our DB. Other tables are in use for IS maps or not even used once. We need to define, find and delete unnecessary tables so that we will have a sustainabe DB that we can work on. 

## Cluster_model.php
* t_clstr
* t_cmpny_clstr

## Company_model.php 
* t_cmpny
* t_nace_code_rev2
* t_cmpny_nace_code
* t_cmpny_prsnl
* t_prj_cmpny
* t_prj_cnsltnt
* gis_world **(could be a problem)**
* t_prj
* t_user
* t_cmpny_clstr
* t_cmpny_flow
* t_cmpnnt
* t_cmpny_eqpmnt

## Component_model.php 
* t_cmpny_flow
* t_flow
* t_flow_type
* t_cmpnnt
* t_cmpnt_type
* t_cmpny_flow_cmpnnt
* t_unit
* t_flow
* t_flow_type

## Cost_benefit_model.php
* t_cp_is_candidate
* t_cp_company_project
* t_costbenefit_temp
* **There is a set_cba method that could be a problem here.**

## Cpscoping_model.php 
* t_cp_allocation
* t_cp_company_project
* t_flow
* t_flow_type
* t_cmpny_prcss
* t_cmpny_flow
* t_costbenefit_temp
* t_prcss
* t_unit
* t_is_prj_details
* t_cp_is_candidate
* t_cp_scoping_files **(why there is file table in here?)**
* t_prj_cnsltnt

## Ecotracking_model.php
* t_ecotracking

## Equipment_model.php
* t_eqpmnt
* t_cmpny_prcss
* t_prcss
* t_eqpmnt_type
* t_eqpmnt_type_attrbt
* t_cmpny_eqpmnt
* t_cmpny
* t_unit

## Flow_model.php
* t_cmpny_flow
* t_flow
* t_flow_type
* t_flow_family
* t_unit
* t_user_ep_values

## Password_model.php
* t_user

## Process_model.php
* t_cmpny_prcss
* t_prcss_family
* t_prcss
* t_flow
* t_cmpny_flow_prcss
* t_cmpny_flow
* t_flow_family
* t_flow_type
* t_unit
* t_cmpny_prcss_eqpmnt_type
* t_cmpny_eqpmnt

## Product_model.php
* t_prdct

## Project_model.php
* t_prj
* t_prj_statusc **(do we really need this?)**
* t_prj_cmpny
* t_prj_cnsltnt
* t_prj_cntct_prsnl
* t_cmpny
* t_user

## Search_model.php
* t_cmpny
* t_prj

## User_model.php
* t_user
* t_role
* t_cmpny_prsnl
* t_cmpny
* t_prj
* t_prj_cntct_prsnl
* t_prj_cmpny
* t_prj_cnsltnt