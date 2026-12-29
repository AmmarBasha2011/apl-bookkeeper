Last updated: 2026-12-23

# مكتبة bookkeeper للغة APL

مكتبة bookkeeper للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `bookkeeper`.

## التثبيت

```
عمار مكتبة تحميل bookkeeper
```

أو من داخل مشروعك:

```apl
استورد bookkeeper
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `bookkeeper`، فلازم تكون متسطبة:

```
pip install apache-bookkeeper-client
```

## الكلمات اللي بتضيفها

**254 عنصراً عربياً** (الدوال: 213، الثوابت: 41).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `مكتبة_أنواع_إنشاء_تدفق_ريسبونس` | `bookkeeper.types.CreateStreamResponse` | دالة |
| `مكتبة_أنواع_إنشاء_تدفق_ريكويست` | `bookkeeper.types.CreateStreamRequest` | دالة |
| `مكتبة_أنواع_إنشاء_ناميسباك_ريسبونس` | `bookkeeper.types.CreateNamespaceResponse` | دالة |
| `مكتبة_أنواع_إنشاء_ناميسباك_ريكويست` | `bookkeeper.types.CreateNamespaceRequest` | دالة |
| `مكتبة_أنواع_احذف_تدفق_ريسبونس` | `bookkeeper.types.DeleteStreamResponse` | دالة |
| `مكتبة_أنواع_احذف_تدفق_ريكويست` | `bookkeeper.types.DeleteStreamRequest` | دالة |
| `مكتبة_أنواع_احذف_مدى_ريسبونس` | `bookkeeper.types.DeleteRangeResponse` | دالة |
| `مكتبة_أنواع_احذف_مدى_ريكويست` | `bookkeeper.types.DeleteRangeRequest` | دالة |
| `مكتبة_أنواع_احذف_ناميسباك_ريسبونس` | `bookkeeper.types.DeleteNamespaceResponse` | دالة |
| `مكتبة_أنواع_احذف_ناميسباك_ريكويست` | `bookkeeper.types.DeleteNamespaceRequest` | دالة |
| `مكتبة_أنواع_بارينت_رانجيس` | `bookkeeper.types.ParentRanges` | دالة |
| `مكتبة_أنواع_بارينت_رانجيس_قائمة` | `bookkeeper.types.ParentRangesList` | دالة |
| `مكتبة_أنواع_باندويدث_باسيد_قسّم_بوليسي` | `bookkeeper.types.BandwidthBasedSplitPolicy` | دالة |
| `مكتبة_أنواع_بوت_ريسبونس` | `bookkeeper.types.PutResponse` | دالة |
| `مكتبة_أنواع_بوت_ريكويست` | `bookkeeper.types.PutRequest` | دالة |
| `مكتبة_أنواع_تدفق_اسم` | `bookkeeper.types.StreamName` | دالة |
| `مكتبة_أنواع_تدفق_بروبيرتيس` | `bookkeeper.types.StreamProperties` | دالة |
| `مكتبة_أنواع_تدفق_كونفيجوراتيون` | `bookkeeper.types.StreamConfiguration` | دالة |
| `مكتبة_أنواع_تدفق_ميتاداتا` | `bookkeeper.types.StreamMetadata` | دالة |
| `مكتبة_أنواع_تكسن_ريسبونس` | `bookkeeper.types.TxnResponse` | دالة |
| `مكتبة_أنواع_تكسن_ريكويست` | `bookkeeper.types.TxnRequest` | دالة |
| `مكتبة_أنواع_ثابت_مدى_قسّم_بوليسي` | `bookkeeper.types.FixedRangeSplitPolicy` | دالة |
| `مكتبة_أنواع_جلب_اكتيف_رانجيس_ريسبونس` | `bookkeeper.types.GetActiveRangesResponse` | دالة |
| `مكتبة_أنواع_جلب_اكتيف_رانجيس_ريكويست` | `bookkeeper.types.GetActiveRangesRequest` | دالة |
| `مكتبة_أنواع_جلب_تدفق_ريسبونس` | `bookkeeper.types.GetStreamResponse` | دالة |
| `مكتبة_أنواع_جلب_تدفق_ريكويست` | `bookkeeper.types.GetStreamRequest` | دالة |
| `مكتبة_أنواع_جلب_ستوراج_كونتينير_يندبوينت_ريسبونس` | `bookkeeper.types.GetStorageContainerEndpointResponse` | دالة |
| `مكتبة_أنواع_جلب_ستوراج_كونتينير_يندبوينت_ريكويست` | `bookkeeper.types.GetStorageContainerEndpointRequest` | دالة |
| `مكتبة_أنواع_جلب_ناميسباك_ريسبونس` | `bookkeeper.types.GetNamespaceResponse` | دالة |
| `مكتبة_أنواع_جلب_ناميسباك_ريكويست` | `bookkeeper.types.GetNamespaceRequest` | دالة |
| `مكتبة_أنواع_حجم_باسيد_سيجمينت_رولينج_بوليسي` | `bookkeeper.types.SizeBasedSegmentRollingPolicy` | دالة |
| `مكتبة_أنواع_راوتينج_هيدير` | `bookkeeper.types.RoutingHeader` | دالة |
| `مكتبة_أنواع_ريتينتيون_بوليسي` | `bookkeeper.types.RetentionPolicy` | دالة |
| `مكتبة_أنواع_ريسبونس_هيدير` | `bookkeeper.types.ResponseHeader` | دالة |
| `مكتبة_أنواع_ريسبونس_وب` | `bookkeeper.types.ResponseOp` | دالة |
| `مكتبة_أنواع_ريكويست_وب` | `bookkeeper.types.RequestOp` | دالة |
| `مكتبة_أنواع_ريلاتيد_رانجيس` | `bookkeeper.types.RelatedRanges` | دالة |
| `مكتبة_أنواع_ستوراج_كلينت_سيتينجس` | `bookkeeper.types.StorageClientSettings` | دالة |
| `مكتبة_أنواع_ستوراج_كونتينير_يندبوينت` | `bookkeeper.types.StorageContainerEndpoint` | دالة |
| `مكتبة_أنواع_سيجمينت_رولينج_بوليسي` | `bookkeeper.types.SegmentRollingPolicy` | دالة |
| `مكتبة_أنواع_قسّم_بوليسي` | `bookkeeper.types.SplitPolicy` | دالة |
| `مكتبة_أنواع_كومبار` | `bookkeeper.types.Compare` | دالة |
| `مكتبة_أنواع_مدى_بروبيرتيس` | `bookkeeper.types.RangeProperties` | دالة |
| `مكتبة_أنواع_مدى_ريسبونس` | `bookkeeper.types.RangeResponse` | دالة |
| `مكتبة_أنواع_مدى_ريكويست` | `bookkeeper.types.RangeRequest` | دالة |
| `مكتبة_أنواع_مدى_ميتاداتا` | `bookkeeper.types.RangeMetadata` | دالة |
| `مكتبة_أنواع_مدى_يد` | `bookkeeper.types.RangeId` | دالة |
| `مكتبة_أنواع_مفتاح_مدى` | `bookkeeper.types.KeyRange` | دالة |
| `مكتبة_أنواع_ناميسباك_بروبيرتيس` | `bookkeeper.types.NamespaceProperties` | دالة |
| `مكتبة_أنواع_ناميسباك_كونفيجوراتيون` | `bookkeeper.types.NamespaceConfiguration` | دالة |
| `مكتبة_أنواع_ناميسباك_ميتاداتا` | `bookkeeper.types.NamespaceMetadata` | دالة |
| `مكتبة_أنواع_واحد_ستوراج_كونتينير_يندبوينت_ريسبونس` | `bookkeeper.types.OneStorageContainerEndpointResponse` | دالة |
| `مكتبة_أنواع_واحد_ستوراج_كونتينير_يندبوينت_ريكويست` | `bookkeeper.types.OneStorageContainerEndpointRequest` | دالة |
| `مكتبة_أنواع_وقت_باسيد_ريتينتيون_بوليسي` | `bookkeeper.types.TimeBasedRetentionPolicy` | دالة |
| `مكتبة_أنواع_وقت_باسيد_سيجمينت_رولينج_بوليسي` | `bookkeeper.types.TimeBasedSegmentRollingPolicy` | دالة |
| `مكتبة_أنواع_يندبوينت` | `bookkeeper.types.Endpoint` | دالة |
| `مكتبة_أنواع_ينكريمينت_ريسبونس` | `bookkeeper.types.IncrementResponse` | دالة |
| `مكتبة_أنواع_ينكريمينت_ريكويست` | `bookkeeper.types.IncrementRequest` | دالة |
| `مكتبة_ادمين_كلينت_كلينت` | `bookkeeper.admin.client.Client` | دالة |
| `مكتبة_ادمين_كلينت_كلينت_ناميسباسيس` | `bookkeeper.admin.client.Client.namespaces` | دالة |
| `مكتبة_ادمين_كلينت_كلينت_ناميسباك` | `bookkeeper.admin.client.Client.namespace` | دالة |
| `مكتبة_ادمين_ناميسباسيس_ناميسباسيس` | `bookkeeper.admin.namespaces.Namespaces` | دالة |
| `مكتبة_ادمين_ناميسباسيس_ناميسباسيس_إنشاء` | `bookkeeper.admin.namespaces.Namespaces.create` | دالة |
| `مكتبة_ادمين_ناميسباسيس_ناميسباسيس_احذف` | `bookkeeper.admin.namespaces.Namespaces.delete` | دالة |
| `مكتبة_ادمين_ناميسباسيس_ناميسباسيس_جلب` | `bookkeeper.admin.namespaces.Namespaces.get` | دالة |
| `مكتبة_ادمين_ناميسباك_ناميسباك` | `bookkeeper.admin.namespace.Namespace` | دالة |
| `مكتبة_ادمين_ناميسباك_ناميسباك_إنشاء` | `bookkeeper.admin.namespace.Namespace.create` | دالة |
| `مكتبة_ادمين_ناميسباك_ناميسباك_احذف` | `bookkeeper.admin.namespace.Namespace.delete` | دالة |
| `مكتبة_ادمين_ناميسباك_ناميسباك_جلب` | `bookkeeper.admin.namespace.Namespace.get` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_أضف_روت_مدى_سيرفيك_سيرفيسير_إلى_سيرفير` | `bookkeeper.proto.storage_pb2_grpc.add_RootRangeServiceServicer_to_server` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_أضف_ستوراج_كونتينير_سيرفيك_سيرفيسير_إلى_سيرفير` | `bookkeeper.proto.storage_pb2_grpc.add_StorageContainerServiceServicer_to_server` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_أضف_ميتا_مدى_سيرفيك_سيرفيسير_إلى_سيرفير` | `bookkeeper.proto.storage_pb2_grpc.add_MetaRangeServiceServicer_to_server` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_روت_مدى_سيرفيك_ستوب` | `bookkeeper.proto.storage_pb2_grpc.RootRangeServiceStub` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_روت_مدى_سيرفيك_سيرفيسير` | `bookkeeper.proto.storage_pb2_grpc.RootRangeServiceServicer` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_روت_مدى_سيرفيك_سيرفيسير_إنشاء_تدفق` | `bookkeeper.proto.storage_pb2_grpc.RootRangeServiceServicer.CreateStream` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_روت_مدى_سيرفيك_سيرفيسير_إنشاء_ناميسباك` | `bookkeeper.proto.storage_pb2_grpc.RootRangeServiceServicer.CreateNamespace` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_روت_مدى_سيرفيك_سيرفيسير_احذف_تدفق` | `bookkeeper.proto.storage_pb2_grpc.RootRangeServiceServicer.DeleteStream` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_روت_مدى_سيرفيك_سيرفيسير_احذف_ناميسباك` | `bookkeeper.proto.storage_pb2_grpc.RootRangeServiceServicer.DeleteNamespace` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_روت_مدى_سيرفيك_سيرفيسير_جلب_تدفق` | `bookkeeper.proto.storage_pb2_grpc.RootRangeServiceServicer.GetStream` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_روت_مدى_سيرفيك_سيرفيسير_جلب_ناميسباك` | `bookkeeper.proto.storage_pb2_grpc.RootRangeServiceServicer.GetNamespace` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_ستوراج_كونتينير_سيرفيك_ستوب` | `bookkeeper.proto.storage_pb2_grpc.StorageContainerServiceStub` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_ستوراج_كونتينير_سيرفيك_سيرفيسير` | `bookkeeper.proto.storage_pb2_grpc.StorageContainerServiceServicer` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_ستوراج_كونتينير_سيرفيك_سيرفيسير_جلب_ستوراج_كونتينير_يندبوينت` | `bookkeeper.proto.storage_pb2_grpc.StorageContainerServiceServicer.GetStorageContainerEndpoint` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_ميتا_مدى_سيرفيك_ستوب` | `bookkeeper.proto.storage_pb2_grpc.MetaRangeServiceStub` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_ميتا_مدى_سيرفيك_سيرفيسير` | `bookkeeper.proto.storage_pb2_grpc.MetaRangeServiceServicer` | دالة |
| `مكتبة_بروتو_ستوراج_ب_2_جربك_ميتا_مدى_سيرفيك_سيرفيسير_جلب_اكتيف_رانجيس` | `bookkeeper.proto.storage_pb2_grpc.MetaRangeServiceServicer.GetActiveRanges` | دالة |
| `مكتبة_بروتو_كف_ربك_ب_2_جربك_أضف_تابل_سيرفيك_سيرفيسير_إلى_سيرفير` | `bookkeeper.proto.kv_rpc_pb2_grpc.add_TableServiceServicer_to_server` | دالة |
| `مكتبة_بروتو_كف_ربك_ب_2_جربك_تابل_سيرفيك_ستوب` | `bookkeeper.proto.kv_rpc_pb2_grpc.TableServiceStub` | دالة |
| `مكتبة_بروتو_كف_ربك_ب_2_جربك_تابل_سيرفيك_سيرفيسير` | `bookkeeper.proto.kv_rpc_pb2_grpc.TableServiceServicer` | دالة |
| `مكتبة_بروتو_كف_ربك_ب_2_جربك_تابل_سيرفيك_سيرفيسير_احذف` | `bookkeeper.proto.kv_rpc_pb2_grpc.TableServiceServicer.Delete` | دالة |
| `مكتبة_بروتو_كف_ربك_ب_2_جربك_تابل_سيرفيك_سيرفيسير_بوت` | `bookkeeper.proto.kv_rpc_pb2_grpc.TableServiceServicer.Put` | دالة |
| `مكتبة_بروتو_كف_ربك_ب_2_جربك_تابل_سيرفيك_سيرفيسير_تكسن` | `bookkeeper.proto.kv_rpc_pb2_grpc.TableServiceServicer.Txn` | دالة |
| `مكتبة_بروتو_كف_ربك_ب_2_جربك_تابل_سيرفيك_سيرفيسير_مدى` | `bookkeeper.proto.kv_rpc_pb2_grpc.TableServiceServicer.Range` | دالة |
| `مكتبة_بروتو_كف_ربك_ب_2_جربك_تابل_سيرفيك_سيرفيسير_ينكريمينت` | `bookkeeper.proto.kv_rpc_pb2_grpc.TableServiceServicer.Increment` | دالة |
| `مكتبة_كف_تابل_تابل` | `bookkeeper.kv.table.Table` | دالة |
| `مكتبة_كف_تابل_تابل_احذف` | `bookkeeper.kv.table.Table.delete` | دالة |
| `مكتبة_كف_تابل_تابل_احذف_نص` | `bookkeeper.kv.table.Table.delete_str` | دالة |
| `مكتبة_كف_تابل_تابل_بوت` | `bookkeeper.kv.table.Table.put` | دالة |
| `مكتبة_كف_تابل_تابل_بوت_نص` | `bookkeeper.kv.table.Table.put_str` | دالة |
| `مكتبة_كف_تابل_تابل_جلب` | `bookkeeper.kv.table.Table.get` | دالة |
| `مكتبة_كف_تابل_تابل_جلب_نص` | `bookkeeper.kv.table.Table.get_str` | دالة |
| `مكتبة_كف_تابل_تابل_ينكر` | `bookkeeper.kv.table.Table.incr` | دالة |
| `مكتبة_كف_تابل_تابل_ينكر_نص` | `bookkeeper.kv.table.Table.incr_str` | دالة |
| `مكتبة_كف_فوتوريس_فوتور` | `bookkeeper.kv.futures.Future` | دالة |
| `مكتبة_كف_فوتوريس_فوتور_أضف_دون_رد_نداء` | `bookkeeper.kv.futures.Future.add_done_callback` | دالة |
| `مكتبة_كف_فوتوريس_فوتور_استثناء` | `bookkeeper.kv.futures.Future.exception` | دالة |
| `مكتبة_كف_فوتوريس_فوتور_دون` | `bookkeeper.kv.futures.Future.done` | دالة |
| `مكتبة_كف_فوتوريس_فوتور_رونينج` | `bookkeeper.kv.futures.Future.running` | دالة |
| `مكتبة_كف_فوتوريس_فوتور_ضبط_استثناء` | `bookkeeper.kv.futures.Future.set_exception` | دالة |
| `مكتبة_كف_فوتوريس_فوتور_ضبط_نتيجة` | `bookkeeper.kv.futures.Future.set_result` | دالة |
| `مكتبة_كف_فوتوريس_فوتور_كانسيل` | `bookkeeper.kv.futures.Future.cancel` | دالة |
| `مكتبة_كف_فوتوريس_فوتور_كانسيليد` | `bookkeeper.kv.futures.Future.cancelled` | دالة |
| `مكتبة_كف_فوتوريس_فوتور_نتيجة` | `bookkeeper.kv.futures.Future.result` | دالة |
| `مكتبة_كف_كلينت_كلينت` | `bookkeeper.kv.client.Client` | دالة |
| `مكتبة_كف_كلينت_كلينت_تابل` | `bookkeeper.kv.client.Client.table` | دالة |
| `مكتبة_كومون_إعادة_محاولة_أسّي_نوم_جينيراتور` | `bookkeeper.common.retry.exponential_sleep_generator` | دالة |
| `مكتبة_كومون_إعادة_محاولة_إعادة_محاولة` | `bookkeeper.common.retry.Retry` | دالة |
| `مكتبة_كومون_إعادة_محاولة_إعادة_محاولة_تارجيت` | `bookkeeper.common.retry.retry_target` | دالة |
| `مكتبة_كومون_إعادة_محاولة_إعادة_محاولة_ويث_تأخير` | `bookkeeper.common.retry.Retry.with_delay` | دالة |
| `مكتبة_كومون_إعادة_محاولة_إعادة_محاولة_ويث_محمول` | `bookkeeper.common.retry.Retry.with_predicate` | دالة |
| `مكتبة_كومون_إعادة_محاولة_إعادة_محاولة_ويث_موعد_نهائي` | `bookkeeper.common.retry.Retry.with_deadline` | دالة |
| `مكتبة_كومون_إعادة_محاولة_يف_استثناء_نوع` | `bookkeeper.common.retry.if_exception_type` | دالة |
| `مكتبة_كومون_بروتوبوف_هيلبيرس_تشيك_ونيوف` | `bookkeeper.common.protobuf_helpers.check_oneof` | دالة |
| `مكتبة_كومون_بروتوبوف_هيلبيرس_جلب` | `bookkeeper.common.protobuf_helpers.get` | دالة |
| `مكتبة_كومون_بروتوبوف_هيلبيرس_جلب_ميساجيس` | `bookkeeper.common.protobuf_helpers.get_messages` | دالة |
| `مكتبة_كومون_بروتوبوف_هيلبيرس_ضبط` | `bookkeeper.common.protobuf_helpers.set` | دالة |
| `مكتبة_كومون_بروتوبوف_هيلبيرس_ضبط_افتراضي` | `bookkeeper.common.protobuf_helpers.setdefault` | دالة |
| `مكتبة_كومون_بروتوبوف_هيلبيرس_فروم_أي_ب` | `bookkeeper.common.protobuf_helpers.from_any_pb` | دالة |
| `مكتبة_كومون_بروتوبوف_هيلبيرس_فيلد_ماسك` | `bookkeeper.common.protobuf_helpers.field_mask` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_إلى_رفك_3339` | `bookkeeper.common.datetime_helpers.to_rfc3339` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_إلى_ميكروسيكوندس` | `bookkeeper.common.datetime_helpers.to_microseconds` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_إلى_ميليسيكوندس` | `bookkeeper.common.datetime_helpers.to_milliseconds` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_تاريخ_ووقت_ويث_نانوسيكوندس` | `bookkeeper.common.datetime_helpers.DatetimeWithNanoseconds` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_تاريخ_ووقت_ويث_نانوسيكوندس_رفك_3339` | `bookkeeper.common.datetime_helpers.DatetimeWithNanoseconds.rfc3339` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_تاريخ_ووقت_ويث_نانوسيكوندس_فروم_رفك_3339` | `bookkeeper.common.datetime_helpers.DatetimeWithNanoseconds.from_rfc3339` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_فروم_رفك_3339` | `bookkeeper.common.datetime_helpers.from_rfc3339` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_فروم_رفك_3339_نانوس` | `bookkeeper.common.datetime_helpers.from_rfc3339_nanos` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_فروم_ميكروسيكوندس` | `bookkeeper.common.datetime_helpers.from_microseconds` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_فروم_يسو_8601_تاريخ` | `bookkeeper.common.datetime_helpers.from_iso8601_date` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_فروم_يسو_8601_وقت` | `bookkeeper.common.datetime_helpers.from_iso8601_time` | دالة |
| `مكتبة_كومون_تاريخ_ووقت_هيلبيرس_وتكنو` | `bookkeeper.common.datetime_helpers.utcnow` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_إنشاء_تشانيل` | `bookkeeper.common.grpc_helpers.create_channel` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_تشانيل_ستوب` | `bookkeeper.common.grpc_helpers.ChannelStub` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_تشانيل_ستوب_أغلق` | `bookkeeper.common.grpc_helpers.ChannelStub.close` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_تشانيل_ستوب_تدفق_تدفق` | `bookkeeper.common.grpc_helpers.ChannelStub.stream_stream` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_تشانيل_ستوب_تدفق_وناري` | `bookkeeper.common.grpc_helpers.ChannelStub.stream_unary` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_تشانيل_ستوب_سوبسكريب` | `bookkeeper.common.grpc_helpers.ChannelStub.subscribe` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_تشانيل_ستوب_وناري_تدفق` | `bookkeeper.common.grpc_helpers.ChannelStub.unary_stream` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_تشانيل_ستوب_وناري_وناري` | `bookkeeper.common.grpc_helpers.ChannelStub.unary_unary` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_تشانيل_ستوب_ونسوبسكريب` | `bookkeeper.common.grpc_helpers.ChannelStub.unsubscribe` | دالة |
| `مكتبة_كومون_جربك_هيلبيرس_وراب_يرورس` | `bookkeeper.common.grpc_helpers.wrap_errors` | دالة |
| `مكتبة_كومون_جينيرال_هيلبيرس_يغلف` | `bookkeeper.common.general_helpers.wraps` | دالة |
| `مكتبة_كومون_راوتير_راوتير_بايتات_هاش_راوتير` | `bookkeeper.common.router.router.BytesHashRouter` | دالة |
| `مكتبة_كومون_راوتير_راوتير_بايتات_هاش_راوتير_جلب_راوتينج_مفتاح` | `bookkeeper.common.router.router.BytesHashRouter.getRoutingKey` | دالة |
| `مكتبة_كومون_سيرفيك_وري_سيرفيك_URI` | `bookkeeper.common.service_uri.ServiceURI` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور` | `bookkeeper.common.future.base.Future` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور_أضف_دون_رد_نداء` | `bookkeeper.common.future.base.Future.add_done_callback` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور_استثناء` | `bookkeeper.common.future.base.Future.exception` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور_دون` | `bookkeeper.common.future.base.Future.done` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور_رونينج` | `bookkeeper.common.future.base.Future.running` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور_ضبط_استثناء` | `bookkeeper.common.future.base.Future.set_exception` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور_ضبط_نتيجة` | `bookkeeper.common.future.base.Future.set_result` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور_كانسيل` | `bookkeeper.common.future.base.Future.cancel` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور_كانسيليد` | `bookkeeper.common.future.base.Future.cancelled` | دالة |
| `مكتبة_كومون_فوتور_أساس_فوتور_نتيجة` | `bookkeeper.common.future.base.Future.result` | دالة |
| `مكتبة_كومون_فوتور_بولينج_بولينج_فوتور` | `bookkeeper.common.future.polling.PollingFuture` | دالة |
| `مكتبة_كومون_فوتور_بولينج_بولينج_فوتور_أضف_دون_رد_نداء` | `bookkeeper.common.future.polling.PollingFuture.add_done_callback` | دالة |
| `مكتبة_كومون_فوتور_بولينج_بولينج_فوتور_استثناء` | `bookkeeper.common.future.polling.PollingFuture.exception` | دالة |
| `مكتبة_كومون_فوتور_بولينج_بولينج_فوتور_دون` | `bookkeeper.common.future.polling.PollingFuture.done` | دالة |
| `مكتبة_كومون_فوتور_بولينج_بولينج_فوتور_رونينج` | `bookkeeper.common.future.polling.PollingFuture.running` | دالة |
| `مكتبة_كومون_فوتور_بولينج_بولينج_فوتور_ضبط_استثناء` | `bookkeeper.common.future.polling.PollingFuture.set_exception` | دالة |
| `مكتبة_كومون_فوتور_بولينج_بولينج_فوتور_ضبط_نتيجة` | `bookkeeper.common.future.polling.PollingFuture.set_result` | دالة |
| `مكتبة_كومون_فوتور_بولينج_بولينج_فوتور_نتيجة` | `bookkeeper.common.future.polling.PollingFuture.result` | دالة |
| `مكتبة_كومون_مهلة_أسّي_مهلة` | `bookkeeper.common.timeout.ExponentialTimeout` | دالة |
| `مكتبة_كومون_مهلة_أسّي_مهلة_ويث_موعد_نهائي` | `bookkeeper.common.timeout.ExponentialTimeout.with_deadline` | دالة |
| `مكتبة_كومون_مهلة_كونستانت_مهلة` | `bookkeeper.common.timeout.ConstantTimeout` | دالة |
| `مكتبة_كومون_ميثود_وراب_ميثود` | `bookkeeper.common.method.wrap_method` | دالة |
| `مكتبة_كومون_وتيل_إلى_بايتات` | `bookkeeper.common.util.to_bytes` | دالة |
| `مكتبة_كومون_وتيل_جديد_هوستنام_ويث_بورت` | `bookkeeper.common.util.new_hostname_with_port` | دالة |
| `مكتبة_كومون_يكسيبتيونس_BK_جربك_استدعاء_خطأ` | `bookkeeper.common.exceptions.BKGrpcCallError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_BK_خطأ` | `bookkeeper.common.exceptions.BKError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_إعادة_محاولة_خطأ` | `bookkeeper.common.exceptions.RetryError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_استثناء_كلاس_فور_بك_ستاتوس_كود` | `bookkeeper.common.exceptions.exception_class_for_bk_status_code` | دالة |
| `مكتبة_كومون_يكسيبتيونس_استثناء_كلاس_فور_جربك_ستاتوس` | `bookkeeper.common.exceptions.exception_class_for_grpc_status` | دالة |
| `مكتبة_كومون_يكسيبتيونس_باد_ريفيسيون_خطأ` | `bookkeeper.common.exceptions.BadRevisionError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_باد_ريكويست` | `bookkeeper.common.exceptions.BadRequest` | دالة |
| `مكتبة_كومون_يكسيبتيونس_باد_فيرسيون_خطأ` | `bookkeeper.common.exceptions.BadVersionError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_تابل_خطأ` | `bookkeeper.common.exceptions.TableError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_تدفق_خطأ` | `bookkeeper.common.exceptions.StreamError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_تدفق_نوت_فاوند_خطأ` | `bookkeeper.common.exceptions.StreamNotFoundError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_تدفق_يكسيستس_خطأ` | `bookkeeper.common.exceptions.StreamExistsError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ستوراج_خطأ` | `bookkeeper.common.exceptions.StorageError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ستوراج_كونتينير_نوت_فاوند_خطأ` | `bookkeeper.common.exceptions.StorageContainerNotFoundError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_سيرفير_خطأ` | `bookkeeper.common.exceptions.ServerError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_فروم_بك_ستاتوس` | `bookkeeper.common.exceptions.from_bk_status` | دالة |
| `مكتبة_كومون_يكسيبتيونس_فروم_تابل_ربك_ريسبونس` | `bookkeeper.common.exceptions.from_table_rpc_response` | دالة |
| `مكتبة_كومون_يكسيبتيونس_فروم_جربك_خطأ` | `bookkeeper.common.exceptions.from_grpc_error` | دالة |
| `مكتبة_كومون_يكسيبتيونس_فروم_جربك_ستاتوس` | `bookkeeper.common.exceptions.from_grpc_status` | دالة |
| `مكتبة_كومون_يكسيبتيونس_فروم_روت_مدى_ربك_ريسبونس` | `bookkeeper.common.exceptions.from_root_range_rpc_response` | دالة |
| `مكتبة_كومون_يكسيبتيونس_فيلور_خطأ` | `bookkeeper.common.exceptions.FailureError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_كلينت_خطأ` | `bookkeeper.common.exceptions.ClientError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_مفتاح_نوت_فاوند_خطأ` | `bookkeeper.common.exceptions.KeyNotFoundError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_مفتاح_يكسيستس_خطأ` | `bookkeeper.common.exceptions.KeyExistsError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ناميسباك_خطأ` | `bookkeeper.common.exceptions.NamespaceError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ناميسباك_نوت_فاوند_خطأ` | `bookkeeper.common.exceptions.NamespaceNotFoundError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ناميسباك_يكسيستس_خطأ` | `bookkeeper.common.exceptions.NamespaceExistsError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ونيكسبيكتيد_خطأ` | `bookkeeper.common.exceptions.UnexpectedError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ونيمبليمينتيد_خطأ` | `bookkeeper.common.exceptions.UnimplementedError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_يليجال_وب_خطأ` | `bookkeeper.common.exceptions.IllegalOpError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ينتيرنال_سيرفير_خطأ` | `bookkeeper.common.exceptions.InternalServerError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ينفاليد_تدفق_اسم_خطأ` | `bookkeeper.common.exceptions.InvalidStreamNameError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ينفاليد_مفتاح_خطأ` | `bookkeeper.common.exceptions.InvalidKeyError` | دالة |
| `مكتبة_كومون_يكسيبتيونس_ينفاليد_ناميسباك_اسم_خطأ` | `bookkeeper.common.exceptions.InvalidNamespaceNameError` | دالة |
| `مكتبة_بروتو_تدفق_ب_2_FIXED` | `bookkeeper.proto.stream_pb2.FIXED` | ثابت |
| `مكتبة_بروتو_تدفق_ب_2_HASH` | `bookkeeper.proto.stream_pb2.HASH` | ثابت |
| `مكتبة_بروتو_تدفق_ب_2_NULL` | `bookkeeper.proto.stream_pb2.NULL` | ثابت |
| `مكتبة_بروتو_تدفق_ب_2_RANGE_اكتيف` | `bookkeeper.proto.stream_pb2.RANGE_ACTIVE` | ثابت |
| `مكتبة_بروتو_تدفق_ب_2_RANGE_فينسيد` | `bookkeeper.proto.stream_pb2.RANGE_FENCED` | ثابت |
| `مكتبة_بروتو_تدفق_ب_2_RANGE_فينسينج` | `bookkeeper.proto.stream_pb2.RANGE_FENCING` | ثابت |
| `مكتبة_بروتو_تدفق_ب_2_RAW` | `bookkeeper.proto.stream_pb2.RAW` | ثابت |
| `مكتبة_بروتو_تدفق_ب_2_TABLE` | `bookkeeper.proto.stream_pb2.TABLE` | ثابت |
| `مكتبة_بروتو_تدفق_ب_2_باندويدث` | `bookkeeper.proto.stream_pb2.BANDWIDTH` | ثابت |
| `مكتبة_بروتو_تدفق_ب_2_تدفق` | `bookkeeper.proto.stream_pb2.STREAM` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_BAD_ريفيسيون` | `bookkeeper.proto.storage_pb2.BAD_REVISION` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_BAD_ريكويست` | `bookkeeper.proto.storage_pb2.BAD_REQUEST` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_BAD_فيرسيون` | `bookkeeper.proto.storage_pb2.BAD_VERSION` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_GROUP_NOT_FOUND` | `bookkeeper.proto.storage_pb2.GROUP_NOT_FOUND` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_GROUP_يكسيستس` | `bookkeeper.proto.storage_pb2.GROUP_EXISTS` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_KEY_NOT_FOUND` | `bookkeeper.proto.storage_pb2.KEY_NOT_FOUND` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_KEY_يكسيستس` | `bookkeeper.proto.storage_pb2.KEY_EXISTS` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_NOT_يمبليمينتيد` | `bookkeeper.proto.storage_pb2.NOT_IMPLEMENTED` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_STALE_GROUP_INFO` | `bookkeeper.proto.storage_pb2.STALE_GROUP_INFO` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_WRONG_GROUP_لوكاتيون` | `bookkeeper.proto.storage_pb2.WRONG_GROUP_LOCATION` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_بارينتس` | `bookkeeper.proto.storage_pb2.PARENTS` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_تدفق_NOT_FOUND` | `bookkeeper.proto.storage_pb2.STREAM_NOT_FOUND` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_تدفق_يكسيستس` | `bookkeeper.proto.storage_pb2.STREAM_EXISTS` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_تشيلدرين` | `bookkeeper.proto.storage_pb2.CHILDREN` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_تشيلدرين_بارينتس` | `bookkeeper.proto.storage_pb2.CHILDREN_PARENTS` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ستريمسنابشوت_NOT_FOUND` | `bookkeeper.proto.storage_pb2.STREAMSNAPSHOT_NOT_FOUND` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ستريمسنابشوت_يكسيستس` | `bookkeeper.proto.storage_pb2.STREAMSNAPSHOT_EXISTS` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_سوكسيس` | `bookkeeper.proto.storage_pb2.SUCCESS` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_فيلور` | `bookkeeper.proto.storage_pb2.FAILURE` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ناميسباك_NOT_FOUND` | `bookkeeper.proto.storage_pb2.NAMESPACE_NOT_FOUND` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ناميسباك_يكسيستس` | `bookkeeper.proto.storage_pb2.NAMESPACE_EXISTS` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ونيكسبيكتيد` | `bookkeeper.proto.storage_pb2.UNEXPECTED` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_يليجال_OP` | `bookkeeper.proto.storage_pb2.ILLEGAL_OP` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ينتيرنال_سيرفير_ERROR` | `bookkeeper.proto.storage_pb2.INTERNAL_SERVER_ERROR` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ينفاليد_GROUP_ID` | `bookkeeper.proto.storage_pb2.INVALID_GROUP_ID` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ينفاليد_KEY` | `bookkeeper.proto.storage_pb2.INVALID_KEY` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ينفاليد_تدفق_NAME` | `bookkeeper.proto.storage_pb2.INVALID_STREAM_NAME` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ينفاليد_ستريمسنابشوت_NAME` | `bookkeeper.proto.storage_pb2.INVALID_STREAMSNAPSHOT_NAME` | ثابت |
| `مكتبة_بروتو_ستوراج_ب_2_ينفاليد_ناميسباك_NAME` | `bookkeeper.proto.storage_pb2.INVALID_NAMESPACE_NAME` | ثابت |
| `مكتبة_بروتو_كف_ستور_ب_2_BYTES` | `bookkeeper.proto.kv_store_pb2.BYTES` | ثابت |
| `مكتبة_بروتو_كف_ستور_ب_2_رقم` | `bookkeeper.proto.kv_store_pb2.NUMBER` | ثابت |
