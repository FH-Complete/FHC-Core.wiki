# General

* Every Table should have a Table Comment
* Tables must be prefixed with "tbl_"
* Views must be prefixed with "vw_"
* Foreignkey Columns should be named like the primary key:
   * e.g. tbl_person.person_id <==> tbl_benutzer.person_id
* Underline should only be used to Name m:n Tables or for prefixing
   * e.g. tbl_prestudentstatus instead of tbl_budget_position

* Keys are always prefixed with the Keytype and contain the Table and Column Name
   * PrimaryKeys are prefixed with pk_
   * UniqueKeys are prefixed with uk_
   * ForeignKeys are prefixed with fk_
   * Indexes are prefixed with idx_
* Sequences should be prefixed with seq_ and contain the Table and Column Name

# Extensions / Addons
* Extension Tables should be placed in the extension Schema
* Addon Tables should be placed in the addon Schema
* Extension Tables must be prefixed with the extension name:
   * e.g. Extension FHC-Core-DSMS should name Tables like "extension.tbl_dsms_whatever"
* Extensions or Addons should never add Columns to Core Tables