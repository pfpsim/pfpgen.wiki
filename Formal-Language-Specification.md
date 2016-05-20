The BNF grammar for the FAD language is as follows.

```bnf
<program> ::= <declaration_list>

<declaration_list> ::= <declaration_list> <declaration>
                     | <empty>

<declaration> ::= <interface_declaration>
                | <service_declaration>
                | <communication_element_declaration>
                | <processing_element_declaration>
                | <import_statement>

<interface_declaration> ::= "interface" <plain_member_spec_list> ";"

<service_declaration> ::= "service" <plain_member_spec_list> ";" 

<communication_element_declaration> ::= "CE" <plain_member_spec> "implements" <id_list> ";"
<id_list> ::= <ID> | <id_list> "," <ID>

<processing_element_declaration> ::= <pe_header> <pe_body> ";"

<import_statement> ::= "import" <dotted_id_list> ";"
<dotted_id_list> ::= <ID> | <dotted_id_list> "." <ID>

<pe_header> ::= "PE" <plain_member_spec>
              | "PE" <plain_member_spec> "implements" <id_list>

<pe_body> ::= "{" <pe_statements> "}"

<pe_statements> ::= <pe_statements> <member_statement>
                  | <pe_statements> <bind_statement>
                  | <empty> 

<bind_statement> ::= "bind" <instance_spec> "{" <instance_list> "}" ";"

<instance_list> ::= <instance_spec> | <instance_list> "," <instance_spec>
 
<instance_spec> ::= <instance_fragment> | <instance_spec> "." <instance_fragment>
                           
<instance_fragment> ::= <ID> | <ID> "[" <INT_LITERAL> "]"


<member_statement> ::= <ID> <member_list> ";"

<member_list> ::= <member_spec> | <member_list> "," <member_spec>  
<member_spec> ::= <plain_member_spec> | <plain_member_spec> <array_fragment>
<array_fragment> ::=  "[" "]" | "[" <INT_LITERAL> "]"
 
<plain_member_spec> ::= <ID> | <ID> "(" <STR_LITERAL> ")" 
<plain_member_spec_list> ::= <plain_member_spec_list> "," <plain_member_spec>
                           | <plain_member_spec> 

```