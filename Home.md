import { Injectable } from '@angular/core'; 
import { HttpClient } from '@angular/common/http'; 
import { of, Observable } from 'rxjs'; 
import { Selo } from './models/selo';
import { SeloResponse } from './models/response';

@Injectable({ providedIn: 'root' 
}) 
export class SelosService { 
  
  private apiUrl = 'https://localhost:7169/api/selo';

private mockSelos: Selo[] = [ 
  { id: 1, nome: 'Teste1', descricao: 'Descrição do Selo Bronze', pontuacaoInicial: 10, pontuacaoFinal:100 }, 
  { id: 2, nome: 'Teste2', descricao: 'Descrição do Selo Prata', pontuacaoInicial: 302, pontuacaoFinal:405 },
  { id: 2, nome: 'Teste2', descricao: 'Descrição do Selo Ouro', pontuacaoInicial: 800, pontuacaoFinal: 900 },
];

constructor(private http: HttpClient) { }

 getSelos(): Observable<Selo[]> {  
   return of(this.mockSelos); 
 }

// getSelos(): Observable<SeloResponse> { 
//   return this.http.get<SeloResponse>(`${this.apiUrl}/list`); 
//  }

// getSeloById(id: number): Observable<Selo> 
// { 
//   return this.http.get<Selo>(`${this.apiUrl}/${id}`); 
// }

getSeloById(id: number): Observable<Selo | null> {  
  const selo = this.mockSelos.find(s => s.id == id) || null;  
  return of(selo);
}

updateSeloMock(selo: Selo): Observable<Selo> {
  const index = this.mockSelos.findIndex(s => s.id == selo.id);
  if (index !== -1) {
    this.mockSelos[index] = selo;
  }
  return of(selo);
}

createSelo(selo: Selo): Observable<Selo> {  
  const newId = this.mockSelos.reduce((acc, cur) => Math.max(acc, cur.id), 0) + 1;
  const newSelo: Selo = { ...selo, id: newId };
  this.mockSelos.push(newSelo);
  return of(newSelo);
}

createSeloApi(selo: Selo): Observable<Selo> {
  return this.http.post<Selo>(`${this.apiUrl}`, selo);
}

updateSelo(selo: Selo): Observable<Selo>{ 
  return this.http.put<Selo>(`${this.apiUrl}/${selo.id}`, selo); 
}

deleteSelo(id: number): Observable<any>
{ 
  return this.http.delete(`${this.apiUrl}/${id}`); } 
}
