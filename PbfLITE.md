# Benchmarks
* results of benchmarks from the PbfLITE.Benchmark project - reading 10000 records with mixed content (strings, numbers, arrays) from a memory stream

``` ini

BenchmarkDotNet=v0.11.3, OS=Windows 10.0.17763.253 (1809/October2018Update/Redstone5)
Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores
.NET Core SDK=2.2.101
  [Host]     : .NET Core 2.2.0 (CoreCLR 4.6.27110.04, CoreFX 4.6.27110.04), 64bit RyuJIT
  DefaultJob : .NET Core 2.2.0 (CoreCLR 4.6.27110.04, CoreFX 4.6.27110.04), 64bit RyuJIT


```
|                        Method |      Mean |     Error |    StdDev | Gen 0/1k Op | Gen 1/1k Op | Gen 2/1k Op | Allocated Memory/Op |
|------------------------------ |----------:|----------:|----------:|------------:|------------:|------------:|--------------------:|
|    ProtobufNetReadAddressBook | 13.924 ms | 0.2781 ms | 0.3616 ms |    968.7500 |    812.5000 |    468.7500 |             5.49 MB |
| GoogleProtobufReadAddressBook | 10.210 ms | 0.2575 ms | 0.5375 ms |    734.3750 |    343.7500 |    125.0000 |             4.03 MB |
|        PbfLiteReadAddressBook |  4.817 ms | 0.0952 ms | 0.1902 ms |    601.5625 |    296.8750 |           - |             3.59 MB |

