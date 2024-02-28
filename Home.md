import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, of } from 'rxjs';
import { map } from 'rxjs/operators';
import { Selo } from './models/selo';
import { SeloResponse } from './models/response';

@Injectable({ providedIn: 'root' })
export class SelosService {
  private apiUrl = 'https://localhost:7169/api/selo';

  private mockSelos: Selo[] = [
    { id: 1, nome: 'Bronze', descricao: 'Descrição do Selo Bronze', pontuacaoInicial: 10, pontuacaoFinal: 100 },
    { id: 2, nome: 'Prata', descricao: 'Descrição do Selo Prata', pontuacaoInicial: 302, pontuacaoFinal: 405 },
    { id: 3, nome: 'Ouro', descricao: 'Descrição do Selo Ouro', pontuacaoInicial: 800, pontuacaoFinal: 900 },
  ];

  constructor(private http: HttpClient) { }

  getSelos(): Observable<Selo[]> {
    // Usando a API real
    return this.http.get<SeloResponse>(`${this.apiUrl}`).pipe(
      map(response => response.data) // Mapeia a resposta para a propriedade 'data' que contém os selos
    );

    // Para usar os dados mock diretamente
    // return of(this.mockSelos);
  }
}
