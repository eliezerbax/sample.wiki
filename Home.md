{
  "inSuccess": true,
  "message": "Registros encontrados com sucesso.",
  "data": [
    {
      "id": 1,
      "descricao": "oi",
      "nome": "oito",
      "pontuacaoInicial": 8,
      "pontuacaoFinal": 88
    },
    {
      "id": 2,
      "descricao": "set",
      "nome": "sete",
      "pontuacaoInicial": 0,
      "pontuacaoFinal": 0
    }
  ],
  "code": 200
}



import { Injectable } from '@angular/core'; 
import { HttpClient } from '@angular/common/http'; 
import { of, Observable } from 'rxjs'; 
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
    return this.http.get(`${this.apiUrl}`);
    //return of(this.mockSelos);
  }