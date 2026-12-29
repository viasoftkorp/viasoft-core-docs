Visão Geral
===========

Lista de issues nessa versão
----------------------------

RFEN-175_

SDKB-102_

SDKB-138_

SDK-374_

SDK-356_

SDK-412_

.. _RFEN-175: https://portal.korp.com.br/projetos/c2fe24bf-5393-742e-e371-237e95e9b08f/lista?identificador=RFEN-175
.. _SDKB-102: https://portal.korp.com.br/projetos/935791cf-dbfc-6432-00ce-8a691531e47f/lista?identificador=SDKB-102
.. _SDKB-138: https://portal.korp.com.br/projetos/935791cf-dbfc-6432-00ce-8a691531e47f/lista?identificador=SDKB-138
.. _SDK-374: https://portal.korp.com.br/projetos/17e7c0ff-587f-363e-4791-8b5ca6ffb9ac/lista?identificador=SDK-374
.. _SDK-356: https://portal.korp.com.br/projetos/17e7c0ff-587f-363e-4791-8b5ca6ffb9ac/lista?identificador=SDK-356
.. _SDK-412: https://portal.korp.com.br/projetos/17e7c0ff-587f-363e-4791-8b5ca6ffb9ac/lista?identificador=SDK-412

Melhorias
---------

* Agora é possível incrementar e obter o valor de um parâmetro inteiro pelo ``ILegacyParametrosService``, utilizando o método ``ReadAutoIncrementInteger``. Irá criar caso o parâmetro não exista, definindo o valor inicial como input.DefaultValue + 1.
* Adicionado novo método ``valorDecimal.ArredondarAbnt()`` (de ``Viasoft.Core.DecimalRounding``), permitindo arredonda um valor decimal para 2 casas decimais utilizando o método de arredondamento "para longe de zero", conforme a norma ABNT NBR 5891. Este método arredonda valores exatamente no meio (como x.xx5) sempre  na direção oposta ao zero (valores positivos são arredondados para cima e negativos para baixo).
* Agora o método ``TriggerRecurringJobAsync`` do serviço ``IBackgroundJobManager`` retorna o id do job que foi "Triggered".
* Agora é possível enviar ``CC`` ao enviar um email pelo serviço ``IEmailSender``. Utilize a propriedade ``Cc`` no ``EmailSenderInput``.
* Agora o proxy pra a controller do Authentication ``AuthenticationProxyController`` expõe a rota ``users/default-image`` responsável por pegar a imagem de placeholder para um usuário que não tem foto.
* Agora é possível configurar quando os valores de propriedades normalizadas para ``IMustHaveCompany`` e ``IMustHaveLegacyCompany`` podem ser sobrescritas :ref:`configurando-override-property-normalizer`.
* Agora é possível adicionar steps customizados ao pipeline de eventos do ServiceBus :ref:`adicionando-step-pipeline-servicebus`.
* Agora é possível configurar uma entidade para ignorar campos conforme versão da base :ref:`ef-property-versioning`.
* Agora o ``ModelCacheKey`` padrão do SDK garante que o modelo EF Core seja cacheado corretamente pela versão do banco, removendo a necessidade de implementar um ``ModelCacheKey``.

Breaking Changes
----------------

* Filtros por TenantId (classes que implementam ``IMustHaveTenant``) e filtros por EnvironmentId (classes que implementam ``IMustHaveEnvironment``) agora avaliam se o schema já está separado por Tenant ou Environment, dessa forma evitando adicionar o WHERE de forma desnecessária (aumentando a performance). Essa breaking change não requer alteração de código.
* A partir da versão ``10.0.58`` do ``Viasoft.Core``, os métodos do ``IApiClientCallBuilder`` não alteram mais o builder injetado: encadeie as chamadas ou guarde o retorno do primeiro método. Código que já segue esse formato não requer alteração. Veja :ref:`chamadas-em-paralelo`.

Correções
---------

* Agora o ``NotificationUpdateId`` é conduzido corretamente para BackgroundJob, portanto enviar notificações pelo ``IPushNotification`` funcionará em jobs
* Agora a checagem de atributos de ``AmbientData`` considera também atributos configurados em classes e métodos. Ex: se uma classe controller base possui ``[CompanyNotRequired]``, a checagem desse atributo será respeitada em classes derivadas.
* A partir da versão ``10.0.58`` do ``Viasoft.Core``, o ``IApiClientCallBuilder`` pode ser usado em chamadas paralelas (``Task.WhenAll``) sem misturar os dados de uma chamada com os de outra :ref:`chamadas-em-paralelo`.
