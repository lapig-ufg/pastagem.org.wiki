## Preparação:

* Mesmo imaginando a simplicidade da atualização, foi realizado um backup do Joomla e do banco de dados.
* Para atualizar o Joomla 2.5 para a versão 3.x, foi necessário seguir todo o [passo á passo](https://docs.joomla.org/Joomla_2.5_to_3.x_Step_by_Step_Migration/pt-br) estipulado pela documentação Joomla.

## Atualização:
* Desabilitar todas as extensões que tiverem "autor", com exceção do autor "Joomla Project".
* A versão que estávamos era a 2.5.11, foi necessário ter a última versão: 2.5.28, antes mesmo de atualizar para versão 3.x.
* Após ter a última versão 2.5.x o Joomla traz o pacote para fazer o Update na tela principal.

## Configuração:
A migração que seria simples acabou tomando mais tempo que imaginamos, foi preciso alterar muita coisa manualmente, como:

**-Banco de Dados**
   * Atualizar as tabelas novas do banco de dados (UPDATE);
   * Inserir informações na tabela nova com a tabela antiga (INSERT);
      **j25_jdownloads_cats** atualizada para **j25_jdownloads_categories**;
      **j25_jdownloads_files** atualizada para **j25_jdownloads_files**;
 
Exemplo:
``/* Categoria Periódicos*/`
`INSERT INTO pastagem2_db.j25_jdownloads_files (`file_title`, `file_alias`, `description`, `description_long`, `file_pic`, `thumbnail`, `thumbnail2`, `thumbnail3`, `price`, `release`, `file_language`, `system`, `license`, `url_license`, `license_agree`, `size`, `date_added`, `file_date`, `publish_from`, `publish_to`, `use_timeframe`, `url_download`, `extern_file`, `extern_site`, `mirror_1`, `mirror_2`, `extern_site_mirror_1`, `extern_site_mirror_2`, `url_home`, `author`, `url_author`, `created_by`, `created_id`, `created_mail`, `modified_by`, `modified_id`, `modified_date`, `submitted_by`, `set_aup_points`, `downloads`, `metakey`, `metadesc`, `update_active`, `custom_field_1`, `custom_field_2`, `custom_field_3`, `custom_field_4`, `custom_field_5`, `custom_field_6`, `custom_field_7`, `custom_field_8`, `custom_field_9`, `custom_field_10`, `custom_field_11`, `custom_field_12`, `custom_field_13`, `custom_field_14`, `access`, `language`, `ordering`, `published`, `checked_out`, `checked_out_time`, `cat_id`) SELECT `file_title`, `file_alias`, `description`, `description_long`, `file_pic`, `thumbnail`, `thumbnail2`, `thumbnail3`, `price`, `release`, `language`, `system`, `license`, `url_license`, `license_agree`, `size`, `date_added`, `file_date`, `publish_from`, `publish_to`, `use_timeframe`, `url_download`, `extern_file`, `extern_site`, `mirror_1`, `mirror_2`, `extern_site_mirror_1`, `extern_site_mirror_2`, `url_home`, `author`, `url_author`, `created_by`, `created_id`, `created_mail`, `modified_by`, `modified_id`, `modified_date`, `submitted_by`, `set_aup_points`, `downloads`, `metakey`, `metadesc`, `update_active`, `custom_field_1`, `custom_field_2`, `custom_field_3`, `custom_field_4`, `custom_field_5`, `custom_field_6`, `custom_field_7`, `custom_field_8`, `custom_field_9`, `custom_field_10`, `custom_field_11`, `custom_field_12`, `custom_field_13`, `custom_field_14`, 1, `jlanguage`, `ordering`, `published`, `checked_out`, `checked_out_time`, 9 FROM pastagem2_db.cp_j25_jdownloads_files  WHERE cat_id=29;``

**-Código:**
Foi preciso alterar alguns arquivos, devido a algumas alterações no template. Arquivos alterados:
* pastagem.css
* index.php

**-Extensões:**
A extensão [Jdownloads](http://extensions.joomla.org/extensions/extension/directory-a-documentation/downloads/jdownloads) precisou ser completamente desinstalada e instalada novamente, devido a versão antiga não ter atualizado automaticamente.

-Extensões já existentes que não precisaram ser modificadas:
* [Latest News Enhanced Extended](http://extensions.joomla.org/profile/extension/news-display/articles-display/latest-news-enhanced-extended) Módulo para organização das Notícias;
* [Dj-Menu](http://extensions.joomla.org/extension/dj-menu) Módulo para organização do Menu.

Outras extensões foram instaladas exclusivamente nessa nova versão, são elas:

* [TLP Team](http://extensions.joomla.org/browse/new/extension/vertical-markets/thematic-directory/tlp-team-component) Componente e Módulo;
* [JUX Timeline](http://extensions.joomla.org/browse/new/extension/news-display/tables-a-lists/jux-timeline) Módulo;
* [Techlineinfo Responsive Social Share](http://extensions.joomla.org/extensions/extension/social-web/techlineinfo-responsive-social-share) Plugin.
